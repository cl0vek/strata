# Strata

A CSV and TSV reader and writer for Cave. It reads RFC 4180 CSV and the
common variations (tab, semicolon or pipe delimiters, another quote byte or
no quoting, comment lines, any line ending), strictly or leniently, from one
buffer or from input that arrives in pieces. It writes the same formats,
quoting a field only when it must. Fields are bytes: nothing is decoded, and
every byte value, NUL included, passes through unchanged.

## Using it

Depend on the package by its source directory in your `quarry.manifest`:

```
entry:src/main.cave
dep:strata=../strata/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Without Quarry, pass the same directory to the compiler:
`cave build main.cave --dep strata=../strata/src`.

## Guide

### Reading

A `Reader` is a small cursor; it does not hold the input. Each call to
`read_record` takes the input buffer and fills a `Record` that you own and
reuse. The third argument, `last`, says that no more input follows.

```cave
fn main() -> i32 {
    let input = std::bytes_from_str("name,qty\npear,3\n\"apple, red\",10\n")
    var r = strata::reader_new(strata::csv())
    var rec = strata::record_new()
    var out: bytes = seq_new()
    var going = true
    while going {
        match strata::read_record(&mut r, &input, true, &mut rec) {
            Row => {
                for i in 0..strata::field_count(&rec) {
                    push(out, '[')
                    strata::field_append(&rec, i, &mut out)
                    push(out, ']')
                }
                push(out, '\n')
            }
            NeedMore => { going = false }   // not returned when `last` is true
            End => { going = false }
            Failed(e) => {
                strata::append_error(&mut out, e)
                going = false
            }
        }
    }
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
[name][qty]
[pear][3]
[apple, red][10]
```

A `Record` keeps the unescaped bytes of all its fields in one buffer,
`rec.data`, and the end offset of each field. Reading the next record
overwrites it, so reading allocates nothing once the record has grown to
the size of the largest record. Fields are reached by index:

| Call | Gives |
|---|---|
| `field_count(&rec)` | the number of fields |
| `field_len(&rec, i)` | the length in bytes, -1 for a bad index |
| `field_append(&rec, i, &mut out)` | appends the bytes to `out` |
| `field_bytes(&rec, i)` | a new `bytes` copy |
| `field_eq_str(&rec, i, "x")`, `field_eq(&rec, i, &b)` | comparison |
| `field_i64(&rec, i)`, `field_f64(&rec, i)` | `Option<i64>`, `Option<f64>` |
| `field_quoted(&rec, i)` | whether it was quoted in the input |
| `rec.data[field_start(&rec, i):field_end(&rec, i)]` | the field as a slice, without a copy |

No accessor traps on a bad index: it gives -1, `false`, `None` or an empty
result. `field_i64` accepts an optional `-` and digits only; `field_f64`
accepts what `std::parse_f64` does. Neither accepts surrounding spaces: set
`trim` in the dialect if the data has them.

### Headers and typed fields

A header is an ordinary record that you keep. `column` finds a field index
by name, `column_ignore_case` does so with ASCII letters of either case
equal, and `duplicate_column` finds a repeated name. All return -1 for
"none".

```cave
fn main() -> i32 {
    let input = std::bytes_from_str("Name,Qty,Price\npear,3,0.5\napple,10,0.25\n")
    var r = strata::reader_new(strata::csv())
    var header = strata::record_new()
    match strata::read_record(&mut r, &input, true, &mut header) {
        Row => { }
        _ => { return 1 }
    }
    if strata::duplicate_column(&header, true) >= 0 {
        return 1
    }
    let qty = strata::column(&header, "Qty")
    let price = strata::column_ignore_case(&header, "price")
    if qty < 0 || price < 0 {
        return 1
    }
    var rec = strata::record_new()
    var total = 0.0
    var going = true
    while going {
        match strata::read_record(&mut r, &input, true, &mut rec) {
            Row => {
                match strata::field_i64(&rec, qty) {
                    Some(n) => {
                        match strata::field_f64(&rec, price) {
                            Some(p) => { total = total + (n as f64) * p }
                            None => { }
                        }
                    }
                    None => { }
                }
            }
            _ => { going = false }
        }
    }
    print(total)
    return 0
}
```

```text
4.0
```

### Input in pieces

To read a file of any size, read it in pieces and pass each piece with
`last` false. `NeedMore` means the piece is used up: every byte of it has
been consumed. A record cut off by the end of the piece is kept, partly
built, in the `Record` and the reader, and the next call continues it. So
the next call gets a buffer holding the *following* bytes (usually the same
buffer refilled), never the old bytes again, and keeps the same `Record`.
When the input ends, call with `last` true; an empty buffer is fine.

```cave
fn zeroed(n: i32) -> bytes {
    var b: bytes = seq_new()
    for i in 0..n {
        push(b, 0)
    }
    return b
}

// Count the records of the file named by the first argument.
fn main() -> i32 {
    var path: bytes = seq_new()
    if args::count() != 2 || !args::get(1, &mut path) {
        return 2
    }
    match fs::open_regular_file_bytes(&path) {
        Ok(f) => {
            var buf = zeroed(65536)
            var r = strata::reader_new(strata::csv())
            var rec = strata::record_new()
            var at_end = false
            while !at_end {
                let n = fs::read_file(&f, &mut buf)
                if n < 0 {
                    return 1
                }
                at_end = n == 0
                var more = true
                while more {
                    match strata::read_record(&mut r, buf[0:n], at_end, &mut rec) {
                        Row => { }
                        NeedMore => { more = false }
                        End => { more = false }
                        Failed(e) => { return 1 }
                    }
                }
            }
            print(r.records)
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

Nothing is looked ahead and nothing is re-read, so the pieces may be cut
anywhere (inside a CR LF, a doubled quote or the byte-order mark) and may be
of any size, and a single field far larger than a piece is still read in
linear time. Memory use is one piece plus the largest record. The tests cut
a document at every offset and require the same records and the same error
positions as reading it whole.

### Writing

A `Writer` appends to a `bytes` buffer that you own. Write the fields of a
record one at a time and end it, or write a whole `Record`.

```cave
fn main() -> i32 {
    var w = strata::writer_new(strata::csv())
    var out: bytes = seq_new()
    strata::write_str(&mut w, &mut out, "name")
    strata::write_str(&mut w, &mut out, "note")
    strata::write_str(&mut w, &mut out, "qty")
    strata::write_str(&mut w, &mut out, "price")
    strata::end_record(&mut w, &mut out)

    strata::write_str(&mut w, &mut out, "apple, red")
    strata::write_str(&mut w, &mut out, "says \"hi\"")
    strata::write_i64(&mut w, &mut out, 10)
    strata::write_f64(&mut w, &mut out, 0.25)
    strata::end_record(&mut w, &mut out)

    var rec = strata::record_new()
    strata::record_push_str(&mut rec, "pear")
    strata::record_push_str(&mut rec, "")
    strata::record_push_str(&mut rec, "3")
    strata::record_push_str(&mut rec, " 0.5")
    strata::write_record(&mut w, &mut out, &rec)
    let done = fs::write_all(1, &out)
    return 0
}
```

```text
name,note,qty,price
"apple, red","says ""hi""",10,0.25
pear,,3," 0.5"
```

A field is written in quotes, with each quote byte in it doubled, when it

- contains the delimiter, the quote byte, CR or LF;
- begins or ends with a space or a tab (so that a trimming reader keeps
  them);
- is the first field of its record and begins with the comment byte (when
  the dialect has `comments` on) or with a UTF-8 byte-order mark;
- is the only field of its record and is empty: it is written as `""`, so
  that the record is not an empty line;

or when the dialect has `quote_all` set. Everything else is written as it
is. What the writer produces is valid for the strict reader, and reading it
back with the same dialect gives the same bytes in the same fields, for any
bytes. The tests check this over generated records in several dialects and
for every byte value.

With `quoting` off nothing can be quoted, so `write_field` refuses (returns
`false` and writes nothing) a field that would not read back: one that
contains the delimiter, CR or LF; one with a leading or trailing space or
tab when `trim` is on; or a first field beginning with the comment byte
(with `comments` on) or a byte-order mark. `write_record` then writes
nothing at all. A record of one empty field is written as an empty line,
which reads back only with `skip_empty_lines` off.

`write_f64` writes the shortest text that reads back to the same value
(`0.1`, `2.0`, `1e+21`); NaN and the infinities are written as `nan`, `inf`
and `-inf`, which `field_f64` does not read.

## Dialects

`csv()` and `tsv()` return a `Dialect`, a plain copyable struct. Change its
fields before creating a reader or a writer:

```cave
fn main() -> i32 {
    var d = strata::csv()
    d.delimiter = ';'
    d.comments = true
    d.trim = true
    d.strict = true
    let input = std::bytes_from_str("# prices\n pear ; \"a;b\" ; 1,5\n")
    var r = strata::reader_new(d)
    var rec = strata::record_new()
    match strata::read_record(&mut r, &input, true, &mut rec) {
        Row => {
            print(strata::field_count(&rec))
            print(strata::field_eq_str(&rec, 0, "pear"))
            print(strata::field_eq_str(&rec, 1, "a;b"))
            print(strata::field_eq_str(&rec, 2, "1,5"))
        }
        _ => { return 1 }
    }
    return 0
}
```

```text
3
true
true
true
```

| Field | `csv()` | Meaning |
|---|---|---|
| `delimiter` | `,` | The byte between fields: any byte but CR, LF and (with `quoting`) the quote byte. `tsv()` sets a tab. |
| `quote` | `"` | The quote byte. |
| `quoting` | `true` | Whether quotes are recognised. Off: every byte but the delimiter, CR and LF is data (plain TSV). |
| `comment`, `comments` | `#`, `false` | With `comments` on, the reader skips a line whose first byte is `comment`. Only the very first byte of a line counts, and not inside a quoted field. |
| `trim` | `false` | The reader drops spaces and tabs around unquoted fields and around a quoted field's quotes. Bytes inside quotes are kept. A blank that is the delimiter or the quote byte is not trimmed. |
| `skip_empty_lines` | `true` | The reader skips lines with no bytes at all. Off: such a line is a record of one empty field. |
| `strict` | `false` | The reader reports malformed quoting instead of recovering. |
| `quote_all` | `false` | The writer quotes every field (ignored with `quoting` off). |
| `crlf` | `false` | The writer ends records with CR LF instead of LF. |
| `max_field_bytes` | 16777216 | Reader limit on one field. |
| `max_fields` | 1048576 | Reader limit on the fields of one record. |
| `max_record_bytes` | 67108864 | Reader limit on the bytes of all fields of one record; at most 1073741824. |

`dialect_ok(&d)` says whether a dialect is usable. A reader made from one
that is not fails every read with `BadDialect`, and a writer made from one
returns `false` from every write.

What the reader always does, in every dialect:

- A record ends at LF, CR LF or a bare CR, or at the end of the input. A
  final line end does not add an empty record.
- A UTF-8 byte-order mark at the very start of the input is skipped.
- A line holding only `""` is a record of one empty field, not an empty
  line. With `trim`, a line holding only blanks is too.
- Records may have different numbers of fields; that is not an error.

## Malformed input: strict and lenient

By default the reader is lenient, and recovers the way Python's `csv`
module does:

| Input | Lenient result | Strict result |
|---|---|---|
| a quote byte inside an unquoted field: `a"b` | kept as data: `a"b` | `QuoteInUnquotedField` at the quote |
| bytes after a closing quote: `"ab"cd` | kept as data up to the next delimiter or line end, further quote bytes too: `abcd`; `"a"b"c"` is `ab"c"` | `TextAfterQuote` at the first such byte |
| the input ends inside a quoted field: `"abc` | the field ends there: `abc` | `UnterminatedQuote` at the opening quote |

With `trim` on, blanks between a closing quote and the delimiter are
dropped in both modes. Without it they are "bytes after a closing quote".

## Errors

`read_record` returns `Failed(e)` with `e.kind`, `e.line` and `e.offset`.
`line` is 1-based and counts LF, CR LF and bare CR, inside quoted fields
too. `offset` is the 0-based byte offset from the start of the whole input,
across all pieces, counting a byte-order mark. `append_error(&mut out, e)`
formats one as `line 3, byte 41: text after a closing quote`.

| Kind | When |
|---|---|
| `QuoteInUnquotedField`, `TextAfterQuote`, `UnterminatedQuote` | strict mode, see above |
| `FieldTooLong`, `TooManyFields`, `RecordTooLong` | a limit of the dialect was passed; the position is the byte that did not fit (for `TooManyFields`, the delimiter that would start one field too many) |
| `BadDialect` | the reader's dialect fails `dialect_ok` |
| `BufferChanged` | the buffer passed is shorter than what the reader had already consumed of it |

After an error the reader stays failed: every later call returns the same
error. The contents of the `Record` are then unspecified.

## API

Types: `Dialect`, `Reader`, `Record`, `Writer`, `ReadResult` (`Row`,
`NeedMore`, `End`, `Failed(ReadError)`), `ReadError` (`kind`, `line`,
`offset`), `ErrorKind`.

| Function | Does |
|---|---|
| `csv() -> Dialect` | The RFC 4180 dialect, read leniently, written with LF. |
| `tsv() -> Dialect` | `csv()` with a tab as the delimiter. |
| `dialect_ok(d: &Dialect) -> bool` | Whether a dialect can be used. |
| `reader_new(dialect: Dialect) -> Reader` | A reader at the start of an input. |
| `read_record(r: &mut Reader, input: &[u8], last: bool, rec: &mut Record) -> ReadResult` | Read the next record into `rec`. |
| `reader_line(r: &Reader) -> i64` | The 1-based line of the next unread byte. |
| `reader_offset(r: &Reader) -> i64` | Input bytes consumed so far, over all buffers. |
| `append_error(out: &mut bytes, e: ReadError)` | Append a one-line description of a read error. |
| `record_new() -> Record` | An empty record. |
| `record_clear(rec: &mut Record)` | Remove every field, keeping the storage. |
| `record_push(rec: &mut Record, field: &[u8])` | Append a field (to build a record for writing). |
| `record_push_str(rec: &mut Record, field: &str)` | The same, for text. |
| `field_count(rec: &Record) -> i32` | The number of fields. |
| `field_len(rec: &Record, i: i32) -> i32` | The length of field `i`, or -1. |
| `field_start(rec: &Record, i: i32) -> i32` | Where field `i` starts in `rec.data`, or 0. |
| `field_end(rec: &Record, i: i32) -> i32` | Where field `i` ends in `rec.data`, or 0. |
| `field_quoted(rec: &Record, i: i32) -> bool` | Whether field `i` was quoted in the input. |
| `field_append(rec: &Record, i: i32, out: &mut bytes) -> bool` | Append field `i` to `out`. |
| `field_bytes(rec: &Record, i: i32) -> bytes` | A copy of field `i`. |
| `field_eq(rec: &Record, i: i32, value: &[u8]) -> bool` | Whether field `i` equals the bytes. |
| `field_eq_str(rec: &Record, i: i32, value: &str) -> bool` | Whether field `i` equals the text. |
| `field_i64(rec: &Record, i: i32) -> Option<i64>` | Field `i` as a decimal integer. |
| `field_f64(rec: &Record, i: i32) -> Option<f64>` | Field `i` as a decimal number. |
| `column(header: &Record, name: &str) -> i32` | Index of the first field named exactly `name`, or -1. |
| `column_ignore_case(header: &Record, name: &str) -> i32` | The same, ignoring ASCII case. |
| `column_bytes(header: &Record, name: &[u8], ignore_case: bool) -> i32` | The same, for a name held as bytes. |
| `duplicate_column(header: &Record, ignore_case: bool) -> i32` | Index of the first field repeating an earlier name, or -1. |
| `writer_new(dialect: Dialect) -> Writer` | A writer at the start of a record. |
| `write_field(w: &mut Writer, out: &mut bytes, field: &[u8]) -> bool` | Append one field, quoted if needed. |
| `write_str(w: &mut Writer, out: &mut bytes, field: &str) -> bool` | The same, for text. |
| `write_i64(w: &mut Writer, out: &mut bytes, value: i64) -> bool` | Append an integer field. |
| `write_f64(w: &mut Writer, out: &mut bytes, value: f64) -> bool` | Append a number field. |
| `end_record(w: &mut Writer, out: &mut bytes) -> bool` | End the record with LF or CR LF. |
| `write_record(w: &mut Writer, out: &mut bytes, rec: &Record) -> bool` | Write every field of `rec` and end the record. |

The struct fields are public, as all Cave struct fields are. Read
`rec.data`, `rec.line`, `rec.offset` and `r.records` freely; change only a
`Dialect`.

## Limits and costs

- Reading and writing take time linear in the bytes handled, and
  `read_record` consumes each input byte once, however the input is cut
  into pieces. `duplicate_column` uses `std::ByteMap`, whose hash is not
  seeded: linear on ordinary headers, but a header built to collide can make
  it quadratic. `column` scans the header: linear in the header per call.
- A `Record` grows to the largest record read and is never shrunk. The three
  limits in the dialect bound it: by default at most 64 MiB of field bytes
  and 1048576 fields (5 bytes each) per record. Lower them for untrusted
  input.
- One input buffer must be shorter than 2 GiB (a Cave sequence limit). The
  whole input may be of any size when it is fed in pieces; line numbers and
  offsets are `i64`.
- No character set is assumed and none is checked. Only the single bytes of
  the dialect, CR, LF, space, tab and the byte-order mark have a meaning, so
  UTF-8 and other ASCII-compatible encodings work; UTF-16 does not.
- Not provided: guessing the dialect, multi-byte delimiters, backslash
  escapes, and checking that every record has the same number of fields
  (compare `field_count` yourself).

## Examples

- `examples/csvstat`: `csvstat FILE` prints the number of records and, per
  column, its name and the minimum, maximum and mean when the column is
  numeric. It reads the file in 64 KiB pieces.
- `examples/csv2tsv`: converts CSV on standard input to tab-separated
  values on standard output, piece by piece.

```sh
quarry build --compiler /path/to/cave --manifest examples/csvstat/quarry.manifest
examples/csvstat/quarry-out data.csv
```

Measured once on a development machine with a generated 52.6 MB file of
790000 records (six columns, some quoted fields with commas, quotes and
line breaks): `csvstat` took 2.6 s and `csv2tsv` 2.6 s as built by Quarry,
which does not optimise, and 0.4 s and 0.45 s built with
`cave build --release`. `csvstat` ran in an address space limited to 6 MB
(`ulimit -v 6000`).

## Tests

```sh
cave test tests/strata_test.cave --dep strata=src
```

The tests cover the examples of RFC 4180 section 2, each dialect option,
each error with its line and offset, documents cut at every offset,
truncated and generated hostile input, the limits, and write-then-read
round trips.

## License

MIT or Apache-2.0, at your option.

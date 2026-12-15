# Changelog

## 0.1.0

First version.

- Dialects: `csv`, `tsv`, `dialect_ok`; delimiter, quote byte or no quoting,
  comment lines, trimming, empty-line handling, strict or lenient parsing,
  and limits on field, field count and record size.
- Reading: `reader_new`, `read_record` into a reusable `Record`, from one
  buffer or from input fed in pieces; LF, CR LF and bare CR line ends; a
  leading byte-order mark is skipped; errors carry a line and a byte offset.
- Fields: `field_count`, `field_len`, `field_start`, `field_end`,
  `field_quoted`, `field_append`, `field_bytes`, `field_eq`, `field_eq_str`,
  `field_i64`, `field_f64`.
- Headers: `column`, `column_ignore_case`, `column_bytes`,
  `duplicate_column`.
- Writing: `writer_new`, `write_field`, `write_str`, `write_i64`,
  `write_f64`, `write_record`, `end_record`; quotes only where needed, or
  always; LF or CR LF.
- Examples: `csvstat`, `csv2tsv`.

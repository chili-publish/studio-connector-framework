# Releases

# 1.0.5
- [Fix][WRS-3318] Fixed previous page token calculation: backward paging now returns only rows before the current page (no overlap, even when near the start of the data), and single-item lookups point to the immediately preceding item

# 1.0.4
- [NO-TICKET] Enable auth settings (staticKey, oAuth2ClientCredentials, oAuthAuthorizationCode, oAuth2ResourceOwnerPassword) in connector config

# 1.0.2

- [NO-TICKET] Add support for CSV files with empty column headers — empty columns are silently ignored and no longer cause errors in GraFx Studio
- [NO-TICKET] Add fail-fast error when all header cells are empty
- [NO-TICKET] Updated Content-Type guidance to reflect that text/plain, text/csv, and application/json are all supported

# 1.0.1

- [NO-TICKET] Fixed content type error message


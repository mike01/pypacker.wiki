This is a summary of all packet classes and their header fields (name, format, default value) excluding convenient access fields (varname_s). Autocompletion won't work in IDEs for `__hdr__`  class var so we have to do it this way.

|Module | Class name | Field name | Format | Default value |
|:------|:-----------|:-----------|:-------|:--------------|
|layer12.modulename|SomeClassName|somename1|H| 0x1234 |
||| somename2 | I | 0x12345678 |
||| somename3 | B | 0x12 |
||| somename4 | None (dynamic) | b"ABC" |
||| somename5 | 4s | b"ABCD" |
||| somename6 | B | None (inactive) |
||| somename7 | None (TriggerList) | |


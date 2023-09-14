This is a continuation of change log. For older versions check https://confluence.opensource.anotheria.net/display/CONFIGUREME/03+Change+Log.

## 2.6.0 (2023-09-14)
* Replace org.json with gson to reduce amount of libraries and unify json handling.
_Note:_ gson is more strict on proper json validity, so make sure your configuration files are valid json (i.e. no missing quotes, misplaced commas etc).

## 2.5.1
* Update dependency to org.json:json to 20230618 due to known vulnerabilities.


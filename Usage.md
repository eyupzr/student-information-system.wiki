# Usage

Start the system first:

```bash
./scripts/start.sh
```

## Commands

| Command | Description |
|---|---|
| `./sis add --id N --name NAME --surname SURNAME --dept DEPT --email EMAIL` | Add a student |
| `./sis list` | List all students |
| `./sis update --id N [--name ..] [--surname ..] [--dept ..] [--email ..]` | Change fields |
| `./sis delete --id N` | Delete a student |

## Example

```bash
./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
./sis list
./sis update --id 1001 --email ali.yilmaz@school.edu
./sis delete --id 1001
```

See MANUAL.md in the repository for the input rules and exit codes.
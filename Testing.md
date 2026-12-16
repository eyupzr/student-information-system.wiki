# Testing

Run all tests inside the project network:

```bash
./scripts/test.sh
```

## Unit tests (7, no database)
- ID parsing
- Name validation
- Department validation
- Email validation
- Option parsing
- New student validation
- Update validation

## Integration tests (6, PostgreSQL)
- Add and list
- Duplicate id is rejected and rolled back
- Duplicate email is rejected
- Update existing student
- Update missing student
- Delete

The same tests run automatically in GitHub Actions on every push and pull request.
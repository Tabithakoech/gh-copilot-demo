# Validator Utility Documentation

## Purpose
The validator utility in `album-viewer/utils/validators.ts` provides functions to validate and parse user input, specifically focused on date validation and parsing. It helps ensure that data passed to your application meets expected formats and requirements, improving reliability and security.

## Available Functions

### `validateAndParseFrenchDate(dateString: string): Date | null`
Validates and parses a date string in French format (DD/MM/YYYY) and converts it to a JavaScript Date object.

**Parameters:**
- `dateString`: A string representing a date in DD/MM/YYYY format

**Returns:**
- `Date` object if the input is valid
- `null` if the input is invalid or malformed

**Usage Example:**
```typescript
import { validateAndParseFrenchDate } from '../utils/validators';

const dateString = '25/12/2020';
const parsedDate = validateAndParseFrenchDate(dateString);

if (parsedDate) {
  console.log('Valid date:', parsedDate); // Date object for December 25, 2020
} else {
  console.log('Invalid date format');
}
```

### `isValidDate(date: Date | null): boolean`
Checks if a Date object is valid (not null and not NaN).

**Parameters:**
- `date`: A Date object or null

**Returns:**
- `true` if the date is valid
- `false` if the date is null or invalid

**Usage Example:**
```typescript
import { isValidDate, validateAndParseFrenchDate } from '../utils/validators';

const dateString = '25/12/2020';
const parsedDate = validateAndParseFrenchDate(dateString);

if (isValidDate(parsedDate)) {
  console.log('Date is valid and can be used');
} else {
  console.log('Date is invalid');
}
```

## Important Notes
- The French date format strictly follows DD/MM/YYYY pattern with forward slashes
- Month values are automatically converted to 0-based indexing (JavaScript Date convention)
- Always validate dates before using them in calculations or storage
- The utility is designed to be extensible; you can add more validation functions as needed
- Validation errors should be handled gracefully and provide meaningful feedback to users

---

# Validator Utility Test Cases

Test cases for the validator utility are located in `album-viewer/tests/validators.test.ts`.

## Purpose
These tests ensure that the validator functions behave as expected for valid and invalid inputs, covering both successful parsing and error cases.

## Test Structure
The tests use Mocha as the test framework with Chai for assertions.

## Test Cases for `validateAndParseFrenchDate`

### Valid Input Test
```typescript
it('should return a valid date for a correct French date string', () => {
    const result = validateAndParseFrenchDate('25/12/2020');
    expect(result).to.be.instanceOf(Date);
    expect(result?.getDate()).to.equal(25);
    expect(result?.getMonth()).to.equal(11); // December (0-based)
    expect(result?.getFullYear()).to.equal(2020);
});
```

### Invalid Date Test
```typescript
it('should return null for an invalid date string', () => {
    const result = validateAndParseFrenchDate('31/02/2020'); // February 31st doesn't exist
    expect(result).to.be.null;
});
```

### Malformed Input Test
```typescript
it('should return null for a malformed date string', () => {
    const result = validateAndParseFrenchDate('25-12-2020'); // Wrong separator
    expect(result).to.be.null;
});
```

## Running Tests
To run the validator tests, use the following command in the `album-viewer` directory:
```bash
npm test
```

## Test Coverage
The current tests cover:
- ✅ Valid French date format parsing
- ✅ Invalid date handling (impossible dates)
- ✅ Malformed input rejection
- ❌ Edge cases (leap years, boundary dates) - *Consider adding*
- ❌ `isValidDate` function testing - *Consider adding*

## Notes for Test Maintenance
- Tests use TypeScript with Mocha and Chai
- Tests cover edge cases and typical usage scenarios
- Run tests regularly to catch regressions and maintain code quality
- Consider adding more test cases for comprehensive coverage

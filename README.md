# Comparo.TestData

Test data repository for the [Comparo](https://github.com/techformist/Comparo) project.

## Contents

This repository contains various test datasets organized by scenario:

- **01-09**: Basic diff scenarios (identical files, minor changes, moderate changes, major changes, reordering)
- **10-12**: Semantic comparison scenarios (JSON and XML property/attribute ordering, array changes, tag changes)
- **13-15**: Large file scenarios (text, JSON, XML)
- **16-20**: Edge cases and mixed format scenarios
- **21+**: Real-world data (Salesforce Apex recipes, git commits, releases, branches)

## Usage

This repository is designed to be used as a git submodule in the main Comparo project:

```bash
# From the Comparo repository root
git submodule add https://github.com/techformist/Comparo.TestData.git Comparo.Tests/TestData
git submodule update --init --recursive
```

## File Structure

Each test scenario folder typically contains:

- `original.*` - The base file for comparison
- `modified.*` - The changed version of the file
- Additional context-specific files

## Contributing

When adding new test data:

1. Create a new numbered folder (e.g., `22_new_scenario`)
2. Include both original and modified versions
3. Add descriptive names that explain the scenario
4. Update this README with the new scenario

## License

This test data is provided for testing purposes as part of the Comparo project.

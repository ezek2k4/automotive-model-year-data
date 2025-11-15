# CLAUDE.md - AI Assistant Guide

## Repository Overview

This repository contains a clean, community-maintained MySQL database of automotive vehicle data spanning from 1909 to 2013, with approximately 7,268 model-year combinations. The data is sourced from Freebase under CC-BY license and is free to use and modify.

**Purpose**: Provide a complete, clean, and free source of vehicle make/model/year data for applications requiring automotive information.

**Current Data Coverage**: 1909-2013 (7,268 records as of last update)

---

## Repository Structure

```
automotive-model-year-data/
├── README.md          # User-facing documentation and basic usage
├── schema.sql         # Database table definition (11 lines)
├── data.sql           # Vehicle data INSERT statements (7,267 lines)
└── CLAUDE.md          # This file - AI assistant guidance
```

### File Descriptions

**schema.sql** (11 lines)
- Defines the `VehicleModelYear` table structure
- Uses InnoDB engine with UTF-8 charset
- Contains proper indexes for query optimization
- Enforces data integrity with UNIQUE constraint

**data.sql** (7,267 lines)
- Single multi-value INSERT statement
- Format: `INSERT INTO VehicleModelYear (year, make, model) VALUES (year, 'Make', 'Model'), ...`
- Sorted chronologically from 1909 to 2013
- Each line represents one vehicle model-year combination

---

## Database Schema Details

### Table: VehicleModelYear

```sql
CREATE TABLE `VehicleModelYear` (
	`id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
	`year` INT(4) UNSIGNED NOT NULL,
	`make` VARCHAR(50) NULL,
	`model` VARCHAR(50) NOT NULL,
	PRIMARY KEY (`id`),
	UNIQUE `U_VehicleModelYear_year_make_model` (`year`, `make`, `model`),
	INDEX `I_VehicleModelYear_year` (`year`),
	INDEX `I_VehicleModelYear_make` (`make`),
	INDEX `I_VehicleModelYear_model` (`model`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

**Key Constraints**:
- `id`: Auto-incrementing primary key
- `year`: 4-digit year (NOT NULL)
- `make`: Vehicle manufacturer (VARCHAR 50, nullable)
- `model`: Vehicle model name (VARCHAR 50, NOT NULL)
- **UNIQUE constraint**: Prevents duplicate (year, make, model) combinations
- **Indexes**: Optimized for queries filtering by year, make, or model

---

## Development Workflows

### Typical User Workflow

```bash
cd automotive-model-year-data
mysql -u root
mysql> use yourDbName;
mysql> source schema.sql;
mysql> source data.sql;
```

### Contributing Data (Pull Request Workflow)

Based on commit history, common contribution patterns include:

1. **Adding Missing Vehicle Models**
   - Add new entries to data.sql
   - Maintain chronological ordering (year ascending)
   - Use format: `(year, 'Make', 'Model')`
   - Ensure proper quoting and escaping

2. **Deduplication**
   - Check for duplicate (year, make, model) combinations
   - Remove exact duplicates
   - Normalize make/model names for consistency

3. **Data Quality Fixes**
   - Fix typos in make/model names
   - Correct year values
   - Remove empty strings or NULL values where inappropriate
   - Fix quoting issues (single quotes in SQL strings)

4. **Commit Message Patterns** (from git history):
   - "updated data.sql per issues submitted"
   - "removed duplicate entries"
   - "fixed empty model strings"
   - "added missing model-years and deduplicated"

---

## Key Conventions for AI Assistants

### Data Format Rules

1. **SQL Formatting**:
   - Single INSERT statement with multiple VALUE tuples
   - Values separated by commas and newlines
   - Each line: `(year, 'Make', 'Model'),`
   - Last entry ends with semicolon: `(year, 'Make', 'Model');`

2. **Data Entry Standards**:
   - Year: 4-digit integer (e.g., 1967, 2013)
   - Make: Properly capitalized manufacturer name (e.g., 'Ford', 'BMW', 'Chevrolet')
   - Model: Official model name with proper capitalization (e.g., 'Mustang', 'Corvette', 'Model T')
   - Special characters in names must be SQL-escaped (apostrophes doubled)

3. **Sorting and Organization**:
   - Primary sort: Year (ascending)
   - Secondary sort: Make (alphabetical within year)
   - Tertiary sort: Model (alphabetical within make)
   - Maintain consistent ordering when adding new entries

### Common Issues to Watch For

Based on commit history, frequently fixed problems include:

1. **Duplicate Entries**
   - Check UNIQUE constraint: (year, make, model)
   - Use SQL to find duplicates before committing:
     ```sql
     SELECT year, make, model, COUNT(*)
     FROM VehicleModelYear
     GROUP BY year, make, model
     HAVING COUNT(*) > 1;
     ```

2. **Data Quality Issues**:
   - Empty model strings (`''`)
   - Inconsistent make names (e.g., 'Chevrolet' vs 'Chevy')
   - Typos in make/model columns
   - Incorrect quoting causing SQL syntax errors
   - Missing commas or extra commas

3. **Make Column Variations** (from "Fix several flaws in make column" commits):
   - Ensure consistent capitalization
   - Use official manufacturer names
   - Handle special characters properly (e.g., Citroën with ë)

### Testing Changes

When modifying data.sql, always validate:

1. **SQL Syntax Validation**:
   ```bash
   mysql -u root yourDbName < schema.sql
   mysql -u root yourDbName < data.sql
   ```

2. **Check for duplicates**:
   ```sql
   SELECT year, make, model, COUNT(*) as count
   FROM VehicleModelYear
   GROUP BY year, make, model
   HAVING count > 1;
   ```

3. **Verify record count**:
   ```sql
   SELECT COUNT(*) FROM VehicleModelYear;
   ```

4. **Check data integrity**:
   ```sql
   -- Find entries with NULL or empty models
   SELECT * FROM VehicleModelYear WHERE model IS NULL OR model = '';

   -- Find entries with suspicious years
   SELECT * FROM VehicleModelYear WHERE year < 1900 OR year > YEAR(NOW()) + 2;
   ```

---

## Git and Branching Strategy

### Branch Structure
- **Main branch**: Stable, production-ready data
- **Feature branches**: Use `claude/claude-md-*` prefix for AI assistant work
- **Community PRs**: Often submitted as patches or direct branch PRs

### Commit Guidelines

1. **Clear, descriptive messages**:
   - Good: "removed duplicate entries"
   - Good: "updated data.sql per issues submitted"
   - Avoid: "fixes", "updates"

2. **Scope of changes**:
   - Group related changes together
   - Separate data additions from deduplication
   - One logical change per commit when possible

3. **Before Committing**:
   - Validate SQL syntax
   - Check for duplicates
   - Verify no data corruption
   - Test in local MySQL instance

---

## Common AI Assistant Tasks

### Task 1: Adding New Vehicle Models

```bash
# 1. Read current data.sql to understand format
# 2. Identify insertion point (maintain year/make/model sorting)
# 3. Add new entries in correct format
# 4. Verify no duplicates created
# 5. Test SQL syntax
# 6. Commit with clear message
```

Example:
```sql
(2010, 'Tesla', 'Roadster'),
(2010, 'Toyota', 'Camry'),
```

### Task 2: Deduplication

```bash
# 1. Load data into temporary database
# 2. Run duplicate detection query
# 3. Identify and remove exact duplicates
# 4. Handle near-duplicates (case sensitivity, spacing)
# 5. Rebuild data.sql with deduplicated entries
# 6. Verify record count and integrity
```

### Task 3: Data Quality Fixes

```bash
# 1. Identify specific issue (from GitHub issue or inspection)
# 2. Locate affected entries in data.sql
# 3. Apply corrections maintaining format
# 4. Validate changes don't introduce new issues
# 5. Test SQL syntax and constraints
```

### Task 4: Extending Year Coverage

When adding newer model years:

```bash
# 1. Research reliable data source
# 2. Add entries for new year(s)
# 3. Append to end of data.sql (maintain chronological order)
# 4. Update README.md with new year range and record count
# 5. Document data source if different from Freebase
```

---

## Data Quality Standards

### Make Names
- Use official manufacturer legal names
- Consistent capitalization (title case)
- Examples: 'Ford', 'General Motors', 'BMW', 'Mercedes-Benz'
- Handle special characters properly: 'Citroën', 'Renault'

### Model Names
- Use official model designations
- Preserve manufacturer's capitalization
- Include generation/series when part of official name
- Examples: 'Corvette', 'Model T', 'F-150', 'GT-R'

### Year Values
- Must be 4-digit year
- Range: 1909 (earliest) to current/near-future years
- No placeholder years (9999, 0000, etc.)

---

## Licensing and Attribution

**License**: CC-BY (Creative Commons Attribution)
**Source**: Freebase (primary source)
**Usage**: Free to use and modify with attribution

When adding data from new sources:
- Ensure compatibility with CC-BY license
- Document source in commit message
- Maintain attribution requirements

---

## Performance Considerations

The database schema is optimized for common query patterns:

1. **Indexed Columns**: year, make, model
2. **Common Queries**:
   ```sql
   -- Get all models for a year
   SELECT * FROM VehicleModelYear WHERE year = 2010;

   -- Get all years for a make
   SELECT * FROM VehicleModelYear WHERE make = 'Ford' ORDER BY year;

   -- Search models
   SELECT * FROM VehicleModelYear WHERE model LIKE '%Mustang%';
   ```

3. **Index Usage**: All common queries utilize existing indexes for optimal performance

---

## Future Considerations

Based on repository activity and community needs:

1. **Potential Enhancements**:
   - Extended year coverage beyond 2013
   - Additional fields (body style, engine, trim levels)
   - Separate table for make/manufacturer metadata
   - Vehicle type classification (car, truck, SUV)

2. **Maintaining Data Quality**:
   - Regular deduplication passes
   - Automated validation scripts
   - Community verification of additions

3. **Backward Compatibility**:
   - Maintain existing schema structure
   - Preserve existing (year, make, model) data
   - Avoid breaking changes to table structure

---

## Troubleshooting Common Issues

### Issue: SQL Syntax Errors

**Symptoms**: MySQL reports syntax error when sourcing data.sql
**Common Causes**:
- Missing comma between entries
- Unescaped single quotes in model names
- Extra comma after last entry before semicolon

**Solution**: Locate line number in error, check format matches pattern

### Issue: Duplicate Entry Error

**Symptoms**: MySQL reports duplicate key error on UNIQUE constraint
**Cause**: Duplicate (year, make, model) combination exists
**Solution**: Find and remove duplicate entry

### Issue: Character Encoding Problems

**Symptoms**: Special characters display incorrectly (e.g., Citroën)
**Solution**: Ensure MySQL connection uses UTF-8 encoding
```sql
SET NAMES utf8;
```

---

## Quick Reference

### File Line Counts
- schema.sql: 11 lines
- data.sql: ~7,267 lines (one per model-year + header)
- Total records: 7,268 model-years

### Data Coverage
- Year range: 1909-2013
- Makes: ~50+ manufacturers
- Models: Thousands of distinct models

### Key Commands
```bash
# Count total entries
wc -l data.sql

# Validate SQL syntax
mysql -u root yourDbName < schema.sql
mysql -u root yourDbName < data.sql

# Check for duplicates in file
sort data.sql | uniq -d
```

---

**Last Updated**: 2025-11-15
**Repository**: automotive-model-year-data
**Primary Maintainer**: Community-driven via pull requests

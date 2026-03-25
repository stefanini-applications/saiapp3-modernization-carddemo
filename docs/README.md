# CardDemo User Story Documentation Framework

This directory contains comprehensive User Story-oriented documentation for the CardDemo mainframe application.

## 📁 Structure

```
docs/
 system-overview.md              # 🎯 Single source of truth (51KB, 1,260 lines)
 module-file-map.md              # 🗺️ File-to-module mapping for coverage
 README.md                       # This file
 site/
    ├── index.html                  # 🏠 Main navigation page
    └── modules/
        ├── authentication/
        │   └── index.html          # Module-specific US guide
        ├── user-management/
        │   └── index.html
        ├── account-management/
        │   └── index.html
        ├── card-management/
        │   └── index.html
        ├── transaction-management/
        │   └── index.html
        ├── bill-payment/
        │   └── index.html
        ├── reporting/
        │   └── index.html
        ├── authorization-processing/
        │   └── index.html          # Optional module
        ├── transaction-type-management/
        │   └── index.html          # Optional module
        ├── mq-integration/
        │   └── index.html          # Optional module
        ├── batch-processing/
        │   └── index.html
        └── data-utilities/
            └── index.html
```

## 🎯 Purpose

This documentation framework enables **engineers and Product Owners** to write **well-structured User Stories** for CardDemo by providing:

 **Comprehensive system overview** with architecture, modules, APIs, and business rules  
 **Module-specific US templates** for consistent story writing  
 **Technical foundation** with components, dependencies, and interfaces  
 **Complexity guidelines** for story point estimation  
 **Acceptance criteria patterns** for testable requirements  
 **File-to-module mapping** for code coverage attribution

## 📚 Key Documents

### 1. system-overview.md (PRIMARY DOCUMENT)
**Purpose:** Single source of truth containing ALL information needed for User Story creation

**Contents:**
- ✅ Platform statistics and technology stack
- ✅ High-level architecture diagrams (Mermaid)
- ✅ Complete module catalog (12 modules)
- ✅ Data models with COBOL structures
- ✅ Business rules by module
- ✅ API documentation with examples
- ✅ User Story templates and patterns
- ✅ Performance budgets and success metrics
- ✅ Readiness considerations and tech debt

**Machine-Readable Module List:**
```markdown
<!-- MODULE_LIST_START -->
**Modules:** authentication, user-management, account-management, 
card-management, transaction-management, bill-payment, reporting, 
authorization-processing, transaction-type-management, mq-integration, 
batch-processing, data-utilities
<!-- MODULE_LIST_END -->
```

### 2. module-file-map.md
**Purpose:** Machine-readable mapping of source files to modules for code coverage reporting

**Format:**
```
<!-- MODULE_FILE_MAP_START -->
path/to/file.cbl = module-name
src/auth/** = authentication
shared/file.cpy = module1, module2
<!-- MODULE_FILE_MAP_END -->
```

**Usage:** Code coverage tools use this file to attribute source files to modules in reports.

### 3. site/index.html
**Purpose:** Interactive navigation hub for all module documentation

**Features:**
- Visual module cards with descriptions
- Statistics dashboard (29 programs, 17 maps, 33 jobs)
- Links to all module guides
- Resource directory

### 4. site/modules/[module]/index.html
**Purpose:** Module-specific User Story development guides

**Each module guide contains:**
- 📋 Overview and business context
- 📝 US templates specific to the module
- ⚡ Development acceleration factors (reusable components)
- 📊 Complexity guidelines (simple/medium/complex)
- ✅ Acceptance criteria examples
- 🔧 Technical foundation (components, dependencies, APIs)
- 📋 Business rules
- 🎨 Implementation patterns (code examples)

## 🚀 How to Use

### For Product Owners

1. **Start Here:** Open `site/index.html` in a browser for visual navigation
2. **System Understanding:** Read `system-overview.md` sections relevant to your feature
3. **Write User Stories:** Use module-specific US templates from module guides
4. **Define Acceptance Criteria:** Reference AC patterns in module guides and system-overview.md

### For Engineers

1. **Technical Deep-Dive:** Read `system-overview.md` for complete technical reference
2. **Module Details:** Review specific module guide for implementation guidance
3. **Business Rules:** Reference business rules section for validation requirements
4. **Code Patterns:** Use implementation patterns from module guides
5. **Story Estimation:** Apply complexity guidelines for story point estimation

### For QA/Testing

1. **Acceptance Criteria:** Extract testable criteria from module guides
2. **Business Rules:** Use business rules as validation checkpoints
3. **Data Models:** Reference data structures for test data creation
4. **APIs:** Use API documentation for integration testing

### For Code Coverage Analysis

1. **Module Attribution:** Reference `module-file-map.md` to map files to modules
2. **Coverage Reports:** Use module list from system-overview.md MODULE_LIST markers
3. **Gap Analysis:** Identify modules with low documentation coverage

## 📊 Modules Overview

### Core Modules (9)
1. **authentication** - User authentication and session management
2. **user-management** - Admin functions for user account management
3. **account-management** - Account information view/update
4. **card-management** - Credit card information management
5. **transaction-management** - Transaction processing and inquiry
6. **bill-payment** - Bill payment processing
7. **reporting** - Transaction reports and statements
8. **batch-processing** - Scheduled batch operations
9. **data-utilities** - System-level data utilities

### Optional Modules (3)
10. **authorization-processing** - Real-time authorization via MQ/IMS/DB2
11. **transaction-type-management** - Transaction type reference data in DB2
12. **mq-integration** - Account inquiries via IBM MQ

## 🔄 Documentation Maintenance

### When to Update

Update this documentation when:
- ✅ New modules are added to the codebase
- ✅ Existing modules are modified (new programs, APIs, business rules)
- ✅ Data models change (copybook structures)
- ✅ Business rules are updated
- ✅ Integration points change (new MQ queues, DB2 tables)

### How to Update

1. **system-overview.md:**
   - Add new module to MODULE_LIST_START section
   - Create detailed module section with all subsections
   - Update architecture diagrams
   - Add business rules
   - Document APIs and data models

2. **module-file-map.md:**
   - Add file mappings for new module files
   - Update existing mappings if files move or are renamed

3. **Module HTML:**
   - Create new `site/modules/[new-module]/index.html`
   - Update `site/index.html` to include new module card

4. **Coverage Tracking:**
   - Report file coverage using code coverage MCP tool as files are analyzed

## 📈 Documentation Coverage

Track which source files have been documented using the code coverage MCP tool:

```bash
# Example: Report coverage after analyzing a file
report_coverage(
  file_path="app/cbl/COSGN00C.cbl",
  ranges=["1:100"],
  doc_reference="Authentication Module - Sign-on Screen"
)
```

**Coverage exclusions:** Files under `docs/` folder are excluded from coverage metrics.

## ✅ Validation Checklist

- [x] `system-overview.md` created at repository root
- [x] All 12 modules documented with MODULE_LIST markers
- [x] Module file map created with MODULE_FILE_MAP markers
- [x] HTML pages created for all 12 modules
- [x] Main index.html navigation page created
- [x] Mermaid diagrams embedded in system-overview.md
- [x] APIs documented with request/response examples
- [x] Business rules documented per module
- [x] US templates provided for each module
- [x] Acceptance criteria patterns included
- [x] Data models documented with COBOL structures
- [x] File-to-module mappings complete

## 📝 Notes

- **Primary Document:** `system-overview.md` is the authoritative source - all other docs reference it
- **Coverage Tool:** Uses MongoDB-backed coverage tracking via code-coverage-mcp
- **Machine-Readable:** MODULE_LIST and MODULE_FILE_MAP markers enable automated processing
- **US-Focused:** All documentation oriented toward User Story creation, not code migration
- **No Assumptions:** Frontend patterns section documents REAL project structure, not assumed patterns

## 📞 Support

For questions about this documentation framework:
1. Review the main README.md in repository root
2. Check system-overview.md for technical details
3. Reference specific module HTML guides
4. Consult module-file-map.md for file mappings

---

**Version:** 1.0  
**Last Updated:** March 25, 2026  
**Framework:** User Story-Oriented Documentation for Mainframe Modernization

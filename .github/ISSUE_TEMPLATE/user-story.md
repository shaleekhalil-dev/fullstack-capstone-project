---
name: User Story
about: Create a user story for the GiftLink application
title: ''
labels: ''
assignees: ''
---

**As a** [ role ]
**I need** [ function ]
**So that** [ benefit ]

### Details and Assumptions
* [document what you know]

### Acceptance Criteria
```gherkin
Given [some context]
When [certain action is taken]
Then [the outcome of action is observed]
cd D:\fullstack-capstone-project
$bt = ([string][char]96) * 3

function Write-Utf8File($relPath, $content) {
    $fullPath = Join-Path (Get-Location) $relPath
    $dir = Split-Path $fullPath -Parent
    if (!(Test-Path $dir)) { New-Item -ItemType Directory -Force -Path $dir | Out-Null }
    $utf8NoBom = New-Object System.Text.UTF8Encoding $false
    [System.IO.File]::WriteAllText($fullPath, $content.Replace('TRIPLE_BT', $bt), $utf8NoBom)
}

# 1. Task 1: .github/ISSUE_TEMPLATE/user-story.md
Write-Utf8File ".github\ISSUE_TEMPLATE\user-story.md" @'
---
name: User Story
about: Create a user story for the GiftLink application
title: ''
labels: ''
assignees: ''
---

**As a** [ role ]
**I need** [ function ]
**So that** [ benefit ]

### Details and Assumptions
* [document what you know]

### Acceptance Criteria
TRIPLE_BTgherkin
Given [some context]
When [certain action is taken]
Then [the outcome of action is observed]
TRIPLE_BT
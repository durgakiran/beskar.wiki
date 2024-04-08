we should be able to provide the functionality of document versioning, such that users would be able to compare changes between versions.

### What is version?
version is published document, which does not have to be latest.

### drafts?
Drafts are unpublished changes per writer, multiple writers can have different drafts.

### Database design
<img width="295" alt="image" src="https://github.com/durgakiran/beskar/assets/17452039/0c2adbf2-ae34-4b33-9c8d-dcbaae266823">

### Story breakdown
#### Preparation phase:
- As a user, I should be able to view, compare and restore to a specific version of all the historically published versions
  - Wireframes
  - Database analysis
#### Implementation phase:
- As a user, I should be able view the history of versions published, and be able to compare them
    - As an engineer, I should have of historical data of all the published versions of data.
    - UI implementation
- As a user, I should be able to restore to a specific version.
- As a user, I should be able to see the latest version of document by default.
- As a user, when I am editing, there should be an indication when there are unpublished changes
  - As an engineer, I should only maintain only one document version in draft state per user, per document and draft version is not considered as actual published version.




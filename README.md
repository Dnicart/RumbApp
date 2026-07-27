# RumbApp — External Links (WIP)

Incomplete feature slice for **[RumbApp](https://github.com/Dnicart/RumbApp)**: a platform that connects bars, clubs, users, and performers.

This repo currently holds a **partial External Links module** — backend API pieces and React UI components for listing, editing, and deleting user-owned external URLs (e.g. social / website links tied to entities). It is **not a runnable app** on its own; files are staged at the repo root without project scaffolding, dependency manifests, or wiring into a full Sabio / RumbApp solution.

---

## What this feature is meant to do

Authenticated users can manage external links associated with entities:

| Action | Status in this repo |
|--------|---------------------|
| List links created by the current user | Partial (API + table UI) |
| Create a new link | Partial (API endpoint present; create form / route UI missing) |
| Update an existing link | Partial (API + edit modal; update request model incomplete) |
| Delete a link | Partial (API + delete button flow) |

Links store a URL, URL type (lookup), entity id, and entity type (lookup), plus audit fields (`CreatedBy`, `DateCreated`, `DateModified`).

---

## Stack

**Backend (C# / ASP.NET Core)** — Sabio-style layered API:

- Domain model, request DTOs, service interface + implementation
- SQL Server via stored procedures (`ExternalLinks_*`)
- Auth via `IAuthenticationService<int>`
- Lookups via `ILookUpService`

**Frontend (React)** — client UI fragments:

- React Bootstrap table / modal
- Formik forms
- SweetAlert2 confirmations
- Sabio debug logging
- Expected client services: `externalLinksService`, `lookUpService` (not included here)

---

## Repository layout

```
.
├── Backend
│   ├── ExternalLink.cs                  # Domain model
│   ├── ExternalLinkAddRequest.cs        # Create DTO
│   ├── ExternalLinkUpdateRequest.cs     # Update DTO (stub / incomplete)
│   ├── IExternalLinkService.cs          # Service contract
│   ├── ExternalLinkService.cs           # Stored-proc data access
│   └── ExternalLinksAPIControllers.cs   # REST controller → api/links
│
├── Frontend
│   ├── LinkListTable.jsx                # Link list page + “Create new Link”
│   ├── LinkListData.jsx                 # Row + edit modal + delete
│   ├── LinkListLookUp.jsx               # UrlTypes lookup options
│   ├── stylelinklist                    # Table styles (intended as .css)
│   ├── stylelinklistdata.css            # Edit/delete button styles
│   └── styleexternallinks.css           # Form styles (create form not present)
│
└── README.md
```

Intended home in a full RumbApp / Sabio solution (approximate):

| File | Typical location |
|------|------------------|
| `ExternalLink.cs` | `Sabio.Models` → `Domain/ExternalLinks` |
| Request DTOs | `Sabio.Models` → `Requests` |
| `IExternalLinkService` / `ExternalLinkService` | `Sabio.Services` |
| `ExternalLinkApiController` | `Sabio.Web.Api` → `Controllers` |
| React components + CSS | Client app under something like `src/components/links/` |

---

## API surface

Base route: `api/links`

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/api/links` | Links for the current user |
| `POST` | `/api/links/createnewlink` | Create link; returns new id |
| `PUT` | `/api/links/{id}` | Update link |
| `DELETE` | `/api/links/{id}` | Delete link by id |

Stored procedures expected by the service:

- `[dbo].[ExternalLinks_Insert]`
- `[dbo].[ExternalLinks_Update]`
- `[dbo].[ExternalLinks_Delete_ById]`
- `[dbo].[ExternalLinks_SelectByCreatedBy]`

---

## Frontend behavior (as written)

1. **`LinkListTable`** loads links via `externalLinksService.GetSelectByCreatedBy()`, maps them into table rows, and navigates to `/links/createnewlink` for create.
2. **`LinkListData`** renders each row (URL type name + URL), with Edit (modal + Formik) and Delete (SweetAlert → API).
3. **`LinkListLookUp`** loads `UrlTypes` from `lookUpService` for the type dropdown.

Client modules referenced but **not in this repo**:

- `services/externalLinksService`
- `services/lookUpService` / `../../services/lookUpService`
- `helper/utils` (`mapLookUpItem`)
- Create-link page at `/links/createnewlink`

---

## Known gaps / incomplete work

Use this as a checklist when finishing the feature:

- [ ] **Not a standalone solution** — no `.csproj`, `package.json`, startup/DI registration, or SQL scripts
- [ ] **`ExternalLinkUpdateRequest.cs`** is a stub (`Class1` under `RumbApp.Requests`); needs a real update model (likely extending the add request with `Id`)
- [ ] **Create UI** missing despite CSS hooks and a navigate target to `/links/createnewlink`
- [ ] **Client service layer** (`externalLinksService`) not included
- [ ] **CSS naming** — `stylelinklist` has no `.css` extension; `LinkListTable` imports `./stylelinklist.css`
- [ ] **Post-mutation refresh** — edit/delete success handlers don’t yet refresh the parent list (noted in code comments)
- [ ] **PropTypes / Formik** mismatches (e.g. `urlTypeId` shape vs string PropTypes; error field name `urlText` vs `url`)
- [ ] **DI / unused usings** on the API controller (e.g. injected `ILookUpService` unused; stray usings)
- [ ] Database scripts and lookup seed data for `UrlTypes` / entity types not present

---

## Integrating into RumbApp

Rough steps once you have the full monorepo / Sabio template:

1. Drop models, requests, service, and controller into the matching Sabio projects; register `IExternalLinkService` → `ExternalLinkService` in DI.
2. Add the four `ExternalLinks_*` stored procedures (and any lookup tables) to SQL Server.
3. Place the React components under the client links feature folder; add `externalLinksService` methods for GET / POST / PUT / DELETE against `api/links`.
4. Register routes for the list page and `/links/createnewlink`.
5. Finish `ExternalLinkUpdateRequest`, the create form, list refresh after edit/delete, and CSS file naming.

---

## Status

**Work in progress.** This repository is a snapshot of an External Links feature mid-implementation, useful as reference or as a starting point to complete and merge into RumbApp—not as a deployable application.

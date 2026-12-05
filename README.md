# eSDScom Editor — modernization fork

A development fork of [esdscom/esdscom-editor](https://github.com/esdscom/esdscom-editor), a schema-driven editor for exchanging electronic safety data sheets and DatasheetFeeds.

The goal is to make the existing editor easier to build, test and maintain with a modern .NET stack while preserving the original project's schema-driven editing model.

**Status:** modernization in progress; not a production or regulatory-compliance release. This branch proposes the .NET 10 upgrade for integration into the fork's default branch. The historical upstream README is preserved below.

## What has changed in this fork

- Target .NET 10 in the client and server projects; update Blazor WebAssembly and related dependencies.
- Replace the Azure SQL database setup with local PostgreSQL, including a Docker Compose development environment and database initialization.
- Update client services and API controllers, address Blazor startup issues, and update Syncfusion integration.
- Modernize the FixXml utility and database-dependent test fixtures.
- Retain the editor's schema-derived element and enumeration model for safety data sheet authoring.

The [upgrade plan and earlier test findings](.github/upgrades/NET10-Upgrade-Plan.md) document the migration background. Those findings report an earlier .NET 10 build and test-environment failures; they are not a fresh verification of this branch.

## Repository layout

| Directory | Purpose |
| --- | --- |
| `Client/` | Blazor WebAssembly editor and schema-derived user interface |
| `Server/` | ASP.NET Core API and data access |
| `Shared/` | Shared types and contracts |
| `FixXml/`, `xsdNavigator/` | XML and schema utilities |
| `db/` | PostgreSQL initialization |
| `Tests/` | Automated tests and database fixtures |

## Build and verification checklist

Prerequisites: .NET 10 SDK, Docker with Compose for the local PostgreSQL environment, and any required Syncfusion licensing/configuration. Use a disposable local development database and keep credentials out of version control.

Suggested verification commands from the repository root (not re-run for this documentation update):

```sh
dotnet restore eSDSCom.Editor.sln
dotnet build eSDSCom.Editor.sln
docker compose up -d
dotnet run --project Server/eSDSCom.Editor.Server.csproj
```

For integration tests, configure `ESDSCOM_TEST_CONNECTION_STRING` (or `TEST_CONNECTION_STRING`) with a dedicated disposable PostgreSQL test database before running `dotnet test eSDSCom.Editor.sln`. Test fixtures may reset database tables; never point them at production or shared business data.

Before an initial release: verify a clean build and test run; exercise import, editing and export against representative non-confidential fixtures; verify dependencies and configuration; confirm upstream licensing and redistribution permissions (including bundled resources and UI dependencies). Do not interpret the modernization as evidence of regulatory compliance.

## Attribution and maintenance

This is an independently developed modernization of the upstream eSDScom editor, not an official release of the original project. Credit for the original architecture and implementation remains with the upstream contributors. The repository-level license and third-party redistribution terms need to be confirmed before a release; no new license is asserted here.

---

## Historical upstream README

The original text below describes the older implementation and is retained for context. Its framework versions, setup guidance and development status do not describe the modernization branch.

### Original project overview

The esdscom-editor project is an open source development effort aimed at giving companies an editor toolset for importing, updating and exporting DatasheetFeeds (called Document Sets in the app) among their business partners.

This project is in its infancy (pre-pre-Alpha!) and under active development. 

The project is based on the **.Net Blazor Web Assembly (WASM) project type.**  The Blazor WASM technology is quite new but seems well-suited to document editing use cases.

It includes **.Net6.0 and C#10** features so if you want to fork,clone or otherwise kick the tires of it you'll need to make sure you have thoese resources available. The solution should work within the Visual Studio 2022 Preview (latest) and Visual Studio Code IDEs.

The editor uses the latest version of the eSDSComXML standard (5.4), the latest set of phrases and a subset of substances downloaded from ECHA. 

The solution is made up of the following projects:

**Client** - this contains the pages that make up the editor web site. Since this is a WASM style project the project also contains a fair amount of C# - usually contained with @code blocks on each page, but there may be classes added from time to time.  There is no session state management, ther AppState component (in the /Shared folder) uses Blazor functionality to maintain user state. The AppState component must be added as a CascadingParameter for each page wishing to work with user state. All Client traffic to the Database is managed by the DataManager class.

**Server** - this contains the API Controllers that intereact with the Client pages. The pattern in place keeps the controller logic quite simple - the main role of a controller is to act as a pass through for HTTP traffic between one or more Brokers and the Client project. 

**Shared** - this contains the models that are used by both the Client and Server projects. There are also some shared classes that expose functionality to the Client and Server projects.

The FixXML and xsdNavigator projects are not part of the application but may be useful at some point.

# how the editor works

The esdscom standard is complex and the supporting xml schemas reflect this complexity and the content contunues to evolve (a good thing!).

The philosophy behind the editor is to present a dynamic interface for editing the current esdscom version with the current phrase catalog.

In order to do this there is a one-time process that runs against all of the xml schema files associated with the escomxml standard. This process extracts the simple and complex
types defined in the standard and organizes them into a SchemaElements.xml file. The SchemaElements.xml file is distributed as part of the Client and lives in the /Data folder. The schema files also define a number of enumerations that describe the allowed choices for a particular schema element. This data is also extracted from the escomxml standard files and saved to an EnumValues.xml file, also in the Client /Data folder.

When the application is launched (the Server project is the startup project) The SchemaElement and EnumValues files form the basis of datasheet editing. The Client project contains an element renderer component (/Pages/Components/ComplexTypeComponent.razor)  that interogates each of the Section's structure and dynamically renders components that support the type of elements that are defined in the Section. So an element defined as a 'string:128' type in the schema is presented to the user as an input component with the appropriate max length, validation rules and help text (if any). Likewise an element defined as 'xs:date' in the schema is presented as a standard date picker control. Since the schema is made up of many,many complex types with various levels of nesting and regional differences there is A LOT of work to do in order to get this right, but the foundation is there.

## Contributors welcome!

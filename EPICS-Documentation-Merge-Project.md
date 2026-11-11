# Overview

The official EPICS documentation is available at [docs.epics-controls.org](https://docs.epics-controls.org/). This is generated via a the [ epics-docs RTD project](https://app.readthedocs.org/projects/epics/). In addition to that, the [epics-base project](https://github.com/epics-base/epics-base) has a separate documentation and workflow for its documentation via another readthedocs pipeline: [ EPICS Base RTD project](https://app.readthedocs.org/projects/epics-base/).

For publication, the EPICS base documentation is organized as a RTD sub-project and is published to [docs.epics-controls.org/projects/base/](https://docs.epics-controls.org/projects/base/).

## Issues with the current Structure

With the current structure there are some issues:

- [Maintance] There are two similar, but independent CI pipelines for building each project which both have to be maintained
- [Contributor] It is not always easy to understand which project one has to contribute to
- [Contributor] The contribution guidelines for epics-base specifically in regards to documentations are not well-defined / non-existent
- [User] Each project has its own navigation bar, which looks different and has a different structure
- [User] It is not clear to the user which link will lead to which documentation source
- [User] Once the user is in the epics-base sub-project space the navigating back to the main docs and/or directly to another topic is not straightforward
- [All] The documentation projects have independent release pipelines. Versioning the EPICS Docs project based on the EPICS base version is not possible, while the EPICS base project has its own feature of how to mark new and/or unlreased additions

## Path Forward

During the [EPICS Codathon in Februray 2026 at Diamond](https://github.com/epics-base/epics-base/wiki/2026-EPICS-Codeathon-and-Documentathon-hosted-by-Diamond) we decided to migrate/merge the EPICS documentation from the epics-docs project into the [epics-base project](https://github.com/epics-base/epics-base).

### Structure

We have to decide on how to structure the general documentation into the file structure of the epics-base project. We probably want to also directly start of with a file structure more closly following the [Diataxis](https://diataxis.fr) method and the approach applied to some of the [Phoebus services documentation rework](https://docs.google.com/document/d/10oipk7mUnPIMryraRGQpPgFCsdGvfIuPCNlf4ueU-sc/edit?tab=t.0#heading=h.473y7nvoa581).

### Migration Plan

We have to decide how a possible migration might look like and prepare/update the contribution guidelines accordingly. We might want to host a dedicated documentathon focusing on this project.

## List of related issues

- [epics-base#783](https://github.com/epics-base/epics-base/issues/783) (PR: [epics-base#814](https://github.com/epics-base/epics-base/pull/814) )
- [epics-base#808](https://github.com/epics-base/epics-base/pull/808)
- [epics-docs#177](https://github.com/epics-docs/epics-docs/issues/177)
- [epics-docs#148](https://github.com/epics-docs/epics-docs/issues/148)
- [epics-docs#167](https://github.com/epics-docs/epics-docs/issues/167)
- [epics-docs#158](https://github.com/epics-docs/epics-docs/issues/158)
- [epics-docs#24](https://github.com/epics-docs/epics-docs/issues/24)
- [epics-docs#160](https://github.com/epics-docs/epics-docs/issues/160)
- [epics-docs#123](https://github.com/epics-docs/epics-docs/issues/123)
- [epics-docs#150](https://github.com/epics-docs/epics-docs/issues/150)
- [epics-docs#165](https://github.com/epics-docs/epics-docs/issues/165)
- [Notes on converting Application Developer Guides](https://github.com/epics-docs/epics-docs/wiki/Notes-on-converting-application-developers-guide)

# Meetings

## 09.11.2026

#### Documentathon and online meetings

- Idea to host a dedicated documentathon around spring 2027, probably early March
- Discussions on structure and design should be done beforehand via online meetings, so that the documentathon can focus on implementing the changes
- aim for roughly a monthly meeting
- should be another meeting before Christmas

#### Overall Approach

- we should come up with how the documentation should look like for the end-user first and figure out how to achieve that technically afterwards
- the idea would be to come up with a new navigation/structure draft for the next meeting
- overall approach should try to follow [Diataxis](https://diataxis.fr)

#### Discussion regarding merging epics-base and epics-docs projects

Issues with that:

- epics base provides versioned docs. If someone looks at a specific older version this person might miss updates to the general sections/instructions which are unrelated to a specific EPICS version (installation instructions, etc)
- creates more PRs which pop up for the core team
- epics-base already has a complex workflow which would get more complex.
- epics-base docs should try to be more focused on code documentation
- there could be technical solutions to pull/push information between the projects (for example to create a unified navigation menu)

[the potential benefits are listed at the top of this page]

#### Readthedocs.com Workflow

- It was mentioned that we could also consider not using the `readthedocs.com` tooling but set up our own CI to have more control, especially if we want to pull/push from different projects
- Are there important features we would miss?

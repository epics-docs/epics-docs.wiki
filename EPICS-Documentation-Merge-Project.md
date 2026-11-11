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

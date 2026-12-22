# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse as a polished, responsive dashboard in `app/`, with project information kept in a separate JSON file. The repository currently has no `app/` directory or application/build manifest, so first confirm the simplest preview approach supported by the Codespace before adding any tooling.

## Responsibilities and file assignments

| Owner | Files | Responsibility |
| --- | --- | --- |
| Planner | No implementation files | Research the repository and preview constraints, define the implementation sequence and shared markup/style contract, and identify risks and validation steps. |
| Coder | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` | Create the semantic dashboard markup and the code needed to render project data; provide representative, deterministic JSON data; configure a repeatable preview that opens `app/index.html` from the app working directory. Keep errors visible and behavior testable. |
| Designer | `app/styles.css` | Style the dashboard as a polished product interface with responsive layout, readable hierarchy, project cards, clear status and priority treatments, accessible contrast and focus states, and consistent visual details. Use stable hooks such as `.dashboard` and `.project-card`. |
| Orchestrator | Integration only; no owned implementation files | Coordinate handoffs, keep file scopes separate, verify the integrated dashboard, and report any unresolved preview or design limitations. |

## Ordered implementation steps

1. **Planner research and contract:** Confirm repository conventions and available Codespace/VS Code preview support. Specify the project fields the dashboard needs and the markup hooks Designer styles. Keep scope to a lightweight frontend unless repository research shows a necessary dependency.
2. **Coder implementation:** Create `app/index.html` and `app/project-data.json`. Render the project list from the JSON data, provide clear empty/error behavior, and use semantic markup and the agreed CSS hooks. Add `.vscode/launch.json` with a deterministic configuration, `cwd` set to `${workspaceFolder}/app`, and a preview that opens `index.html`. Ensure the preview serves the app over HTTP if the page loads the JSON with `fetch()`.
3. **Designer styling:** Create `app/styles.css` against the agreed hooks and dashboard content. Check responsive behavior, accessibility, and consistency across the populated and relevant edge states.
4. **Integration and validation:** Orchestrator checks that data, markup, styles, and launch configuration work together; Coder addresses implementation defects in its assigned files and Designer addresses visual defects in its stylesheet.

## Dependencies and parallel work

- Planner's initial research and the markup/data/style contract come first; both implementation owners depend on it.
- Coder and Designer can work in parallel after the contract is agreed because their file assignments are separate. Coder owns markup and its hooks; Designer styles only the agreed hooks and does not edit HTML or data.
- Integration depends on both workstreams being complete. If the agreed markup contract must change, pause styling and coordinate the change before either owner edits the other's files.
- The launch setup depends on preview capabilities available in the Codespace. If the repository lacks a suitable existing server/debugger, Coder should select the smallest supported option and document any added dependency rather than assuming `file://` can load JSON.

## Validation expectations

- Confirm `app/project-data.json` parses as valid JSON and includes the fields used by the dashboard.
- Open the dashboard using the launch configuration and verify the page, styles, and project data load without console or network errors.
- Check populated data and relevant edge cases such as an empty project list or unavailable data; failures should be communicated clearly.
- Verify responsive layout at narrow and wide viewport sizes, semantic structure, keyboard focus visibility, readable contrast, and clear status/priority labels.
- Confirm the launch configuration is valid, uses `${workspaceFolder}/app` as its working directory, and opens `index.html`; run any repository-supported checks discovered during Planner research.

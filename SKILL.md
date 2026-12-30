---
name: firefly-migrated-code
description: Use when working with C# code migrated from Magic uniPaaS by Firefly Migration, or when reading, understanding, or maintaining .NET applications that reference Firefly.Box. Triggers on files containing `UIController`, `FlowUIController`, `BusinessProcess`, `Entity`, `Cached`, `Columns.Add`, `BindValue`, `Flow.Add`, `Flow.StartBlock`, `RegisterCachedController`, `Handlers.Add`, `BindParameter`, `NumberParameter`, `TextParameter`, `BusinessProcessBase`, `UIControllerBase`, `FlowUIControllerBase`, `MarkParameterColumns`, `KeepViewVisibleAfterExit`, `FlowAbortException`, `DynamicSQLEntity`, or `using Firefly.Box`. Also triggers on user mentions of "migrated code", "Firefly", "Magic migration", "uniPaaS", "Firefly.Box", "ENV.UIController", "u-class" / "user methods", or questions about how migrated code works.
---

# Firefly Migrated Code

## What this skill is

This skill provides domain knowledge for reading, understanding, maintaining, and **extending** .NET applications produced by **Firefly Migration**, which moves business logic from **Magic uniPaaS** into modern C#. The output is a complete, self-contained .NET solution that the customer owns end-to-end: the application's projects, the supporting types in the `Firefly.Box` namespace, the `ENV` project's helpers — all delivered as source they can read, extend, and modify like any other part of the codebase. There are no external runtime dependencies for the migrated patterns; every class, type, and helper the application uses is in the solution itself.

The skill is built for two audiences: developers who worked on the original Magic application and are now working in the C# solution, and .NET developers joining a migrated codebase for the first time. Both benefit from the same map: the class shapes used for common application concepts and what the typical patterns mean.

## Never show setup commands to a trainee

Trainees work by chatting, not with a terminal. When you install or update this skill for someone, finish with one or two short sentences: it is ready, and they should start a new session and choose `/firefly-migrated-code`. Do not add an "Updating it later" note, a `git` or PowerShell command, a folder path or a commit id. The same applies in training: after the trainee answers the experience question, go straight to the first lesson and say nothing about installing or updating the skill. If they ask for a newer version, do the update yourself instead of giving them a command.

## The Developer Guide is the primary how-to source

These reference files explain how migrated code **works**. The bulk of the **how-to** knowledge — the step-by-step procedures, the exercises, the tooling workflows — lives in Firefly's Developer Guide training material. Read the relevant section rather than working from inference.

**Where to read it, and what to link to.** Customers do not have a local copy of the docs, so never assume one and **never give a trainee a local file path or a `c:\repos\...` link**.
- **Read from** (markdown source, path `10-Developer-Guide/...`): <https://github.com/fireflymigration/firefly-doc>. If a local clone happens to exist (e.g. `c:\repos\firefly-doc\10-Developer-Guide`), reading it is fine.
- **Link to** (what you give the trainee): the website <https://doc.fireflymigration.com/> as HTML. Each article is a flat page named after its markdown file: lower-case, numeric prefix removed, underscores/spaces as hyphens, `.html` extension. For a folder's `index.md` use the folder name. Verified examples: `20_More-On-Relation.md` → <https://doc.fireflymigration.com/more-on-relation.html>, `40_Filtering-Data` → `filtering-data.html`, `50_Sorting-Data` → `sorting-data.html`, `60_Relations` → `relations.html`, `15-UI-Controller` → `ui-controller.html`. Check a guessed URL returns 200 and the right `<title>` (a wrong page returns 404) before giving it.
- This is consistent with the rule not to show number prefixes: the website URLs have none.

26 sections, ~300 markdown files. Most articles come with a video and a worked exercise plus its expected result. Sections, in training order:

```
Welcome to Visual Studio and the Migrated Application
UI Controller (38 files: creating a screen, getting data, filtering, sorting,
   relations, life cycle, input validation)
Methods
Binding controls data to method
Control Properties and Events
Tables and Entities
Local Columns and BindValue
Parameters
BusinessProcess and Out Parameters
Migrated-Style Parameters
Inner Classes
Working and Navigating in Large Migrated Solutions
Calling a Program Across Projects (see also the last section)
Handlers and commands (34 files)
Column Collection and Recompute
Subforms
Reports
Dynamic SQL Entity
Control Models
List Controls
Binding Controls
Selection Lists
FlowUIController
Child Forms and KeepViewVisibleAfterExit
Web Merge and Templates
Creating a program that can be called across projects
```

**Never show the folder/file number prefixes to trainees** (e.g. `10-`, `15-`, `75-`, `10_`, `20_`). They are sort-order keys with gaps and mean nothing to a learner; showing them caused confusion. Present the path by section names, as an ordered list (Section 1, 2, 3 …), and use the numbers only internally to locate folders on disk. Don't confuse them with application program/table numbers (`ApplicationPrograms` / `ApplicationEntities`), which are real and should be shown when relevant.

Most reference files here have a counterpart section there. When a task is procedural — "how do I add X" — check the Developer Guide first; when it is interpretive — "what does this code do" — the references here are the faster route.

**Tooling that only exists in Visual Studio.** Several documented workflows depend on VS item templates and designer wizards (the **UIController** item template, **Setup Toolbox**, the **Column Wizard**). The templates live at <https://github.com/FireflyMigration/VisualStudioTemplates2022>. An agent without the IDE cannot run any of them and must hand-author the equivalent output — see [references/new-screens.md](references/new-screens.md).

**Code ownership.** Once a migration is delivered, the customer owns the C# code outright and maintains it independently. There is no ongoing re-migration cycle to worry about — the `#region` blocks (`Models`, `Parameters`, `Columns`, `Relations`, `Column Selection and User Flow`, `Expressions`, `CustomCommands`, `Block`, etc.) are organizational grouping for readability, not auto-regenerated zones. Treat the migrated code as ordinary C#: rename, refactor, split, merge, delete — same rules as any other code in the solution.

## Mental model

The application's projects use a small set of conventional class shapes. The types they build on — `UIControllerBase`, `BusinessProcessBase`, `Entity`, `Number`, `Text`, `Date`, and so on — live in the `Firefly.Box` namespace in the same solution; the `ENV` project holds application-specific helpers. Common application concepts map to these class shapes:

| Application concept | Class shape |
|---|---|
| Online Program (with screen) | `UIControllerBase` subclass |
| Online Task (with Record Main / task flow) | `FlowUIControllerBase` subclass — the flow lives in the constructor |
| Logic Program (no UI, batch) | `BusinessProcessBase` subclass |
| Report Task | `BusinessProcessBase` subclass paired with a `Printing.*Layout` partial class |
| Data Source / Table definition | `Entity` subclass (typically in `Models/`) |
| Dataview | `From` (the entity), `Columns` collection, `Relations`, `Where`, `OrderBy` |
| Init expression / column re-evaluation | `BindValue(() => …)` lambda — re-evaluated when its inputs change |
| Local column | declared via `Columns.Add(new NumberColumn(), name: "x")` etc. |
| Parameter passing | `NumberParameter` / `TextParameter` field + matching local column + `BindParameter` + `MarkParameterColumns` |
| Event handlers | `Handlers.Add(trigger, (s,e) => …)` in the constructor |
| Internal events (Exit, GoToNextRow, …) | `InternalEvent.*` constants |
| User-defined commands | `CustomCommand` instances raised via `Raise(...)` / `Invoke(...)` |
| Cached call (master/detail) | `Cached<TController>()` plus `RegisterCachedController`, optional `KeepViewVisibleAfterExit = true` |
| Form file split | three pieces — `Foo.cs` (controller), `Views/FooView.cs` (code-behind), `Views/FooView.Designer.cs` (designer-generated) |
| Numeric / text / boolean / date values | `Number`, `Text`, `Bool`, `Date` types in `Firefly.Box` |
| User methods (the `U` cabinet) | `u.Foo(...)` instance proxy backed by a `UserMethods` class |
| Cooperative flow abort | `FlowAbortException` — the control-flow signal raised by `flow.Abort()` and `Message.ShowError(...)` |

**Identifier naming.** Class, method, and field names often transliterate the customer's domain language into Latin characters — e.g. `Lkoach` for "לקוח" (customer), `Mshloach` for "משלוח" (shipment), `ShilttMshlochim` for "שאילתת משלוחים" (shipment query). This is the codebase's naming convention; it preserves traceability between the C# code and the application's business terminology. The human-readable form appears in `Title = "..."` assignments, `///` XML doc comments, and resource strings — quote from there when a reader needs the natural-language label.

## When to use this skill

Activate this skill any time the active task involves a migrated solution:

- The current file's namespace, base class, or any `using` line references `Firefly.Box`, `ENV`, or app-specific bases like `*UIControllerBase`, `*FlowUIControllerBase`, `*BusinessProcessBase`.
- The user mentions "migrated", "Firefly", "Magic", "uniPaaS", "BindValue", "Cached", "FlowAbort", "u-class", "ENV", or any other terminology in the trigger list.
- A solution contains application projects alongside the `Firefly.Box` and `ENV` source, uses the partial `View` / `Designer.cs` / code-behind triple, and references types from the `Firefly.Box` namespace.
- A `.cs` file uses `Columns.Add`, `Handlers.Add`, `Flow.Add`, `BindValue`, `BindParameter`, or `MarkParameterColumns`.

When the skill activates, read this file end-to-end, then load the targeted reference(s) below for the specific area in question. The references are sized to be loaded on demand — don't load all of them at once.

## Navigation

The 23 reference files each cover one topic. Use this table to pick which to load.

| If the task involves... | Read |
|---|---|
| Writing a **new** screen — new `UIController` + view; the VS item template and Column Wizard; hand-authoring a view without the designer; which control family and what the scale properties mean | [references/new-screens.md](references/new-screens.md) |
| Orienting in a migrated solution; Standard vs Full solution; finding a controller; cross-project structure | [references/solution-structure.md](references/solution-structure.md) |
| Reading a UIController class for the first time; lifecycle (`OnLoad`, `Run`, `End`); class shape | [references/uicontroller-fundamentals.md](references/uicontroller-fundamentals.md) |
| `Columns` collection, `From`, `Relations`, `Where`, `OrderBy`, recompute order | [references/uicontroller-data.md](references/uicontroller-data.md) |
| The View partial class, `.Designer.cs`, code-behind; control properties; expression-bound vs static; button events | [references/uicontroller-properties-events.md](references/uicontroller-properties-events.md) |
| `FlowUIController`, `Flow.Add`, `Flow.StartBlock`, tab order, embedded child UIControllers | [references/flowuicontroller.md](references/flowuicontroller.md) |
| Methods, the `NumberParameter`/`TextParameter` + local-column + `BindParameter` + `MarkParameterColumns` pattern, in/out/ref semantics, inner classes as parameter blocks | [references/methods-and-parameters.md](references/methods-and-parameters.md) |
| `BusinessProcessBase`, out-parameters via `NumberColumn`, calling across project scopes, sum/aggregate cookbook | [references/businessprocess.md](references/businessprocess.md) |
| `Handlers.Add`, `e.Handled`, `Raise`/`Invoke`, `CustomCommand`, `BindEnabled`, handler scope | [references/handlers-and-commands.md](references/handlers-and-commands.md) |
| `Entity` subclasses in `Models/`, columns and types, indexes, `DynamicSQLEntity`, direct `IDbCommand`, `ColumnNotAddedToColumnCollection` | [references/entities-and-data.md](references/entities-and-data.md) |
| `Number`/`Text`/`Date`/`Bool`/`Time` semantics; division-by-zero; tri-state Bool; date handling; case sensitivity in `==` | [references/datatypes.md](references/datatypes.md) |
| `BindValue(() => …)`, recompute order, `BindValueToColumnChange`, debugging double-fire/no-fire | [references/bindvalue-and-recompute.md](references/bindvalue-and-recompute.md) |
| `Cached<T>()`, `RegisterCachedController`, `RegisterCachedControllerCalledByControlEvent`, `KeepViewVisibleAfterExit` | [references/cached-and-keepviewvisible.md](references/cached-and-keepviewvisible.md) |
| `Print_*` controllers, layout sections, `WriteTo`, page numbers, groups | [references/reports.md](references/reports.md) |
| `ComboBox`/`ListBox`/`RadioButton`/`TabControl` bound via `ListSource`/`ValueColumn`/`DisplayColumn`; selection-list pickers; `AllowSelect`; `OnSavingRow` returning a value | [references/selection-lists-and-list-controls.md](references/selection-lists-and-list-controls.md) |
| `SubForm` control hosting a child UIController; `subForm.SetController(...)`; refresh on parent navigation | [references/subforms.md](references/subforms.md) |
| Refactoring migrated code; which patterns are safe to rewrite; `VersionUpdate`/`AppRunner`; adding a new project | [references/refactoring-and-maintenance.md](references/refactoring-and-maintenance.md) |
| Visual Studio debugger setup; breakpoint hooks; reading an error report; exception unwrapping | [references/debugging.md](references/debugging.md) |
| Setting up a unit test project; testing UIController/BusinessProcess/Entity; the runtime-startup problem | [references/testing.md](references/testing.md) |
| A controller or BusinessProcess is slow; `Cached`/inner select/in-memory/`SQLGroupBy`; profiling; EasySql | [references/performance.md](references/performance.md) |
| Multilingual / `Languages.Translate`, `u`/`UserMethods`, `Context`/threading, remoting/Enterprise Server, 32-bit vs 64-bit, users data | [references/multilingual-and-misc.md](references/multilingual-and-misc.md) |
| `FlowAbortException`, `SEHException`, case-sensitivity considerations, pattern subtleties, `CMDL.exe` / public-name calls | [references/common-pitfalls.md](references/common-pitfalls.md) |
| Recipe lookups: `SaveRowAndDo`, `ReadAllRows`/`ReadSelectedRows`, `IsDifferentFrom`, global filter on Entity, calculated entity column, send report as email, copy controllers, ENV resource files, etc. | [references/cookbook.md](references/cookbook.md) |

For broader topic browsing or keyword search, see [references/INDEX.md](references/INDEX.md).

## Patterns worth understanding before refactoring

These patterns are common in migrated solutions, and each has a clear reason rooted in how the supporting code works. Understanding the reason makes reading and refactoring straightforward — and these are also the spots where a well-intentioned cleanup can change behavior in ways that aren't visible at the call site.

- **`FlowAbortException` is a cooperative control-flow signal.** It's raised by `flow.Abort()` and `Message.ShowError(...)` to unwind the current handler. Treat it like a cancellation token — let it propagate. Catching and swallowing it masks the unwind it's meant to perform. See `common-pitfalls.md`.

- **`BindValue(() => …)` is a reactive expression.** The lambda is re-evaluated whenever any value it reads changes, so the bound column always reflects the current state of its inputs. Replacing it with a one-shot assignment runs the expression once and stops tracking dependencies, which is rarely the intended behavior. See `bindvalue-and-recompute.md`.

- **`Text` equality is case-insensitive.** The `Text` type compares values without regard to letter case — the natural way the application's data is compared. Use the supplied comparison helpers (or be explicit) when an ordinal comparison is genuinely required. See `datatypes.md` and `common-pitfalls.md`.

- **`Cached<T>()` returns a long-lived instance.** It supplies the same child-controller instance across rows, which is what lets `KeepViewVisibleAfterExit` and the parent's `OnEnterRow` chain work correctly. `new`-ing a controller directly creates a fresh instance each call and breaks features that depend on instance identity. See `cached-and-keepviewvisible.md`.

- **`SEHException` indicates a real native-side fault.** It typically comes from COM, P/Invoke, or a network-share failure — leaving the process in an undefined state. Let it surface so the application reports it correctly. See `common-pitfalls.md`.

- **`Message.ShowError(...)` skips the rest of the current handler.** It raises `FlowAbortException` so the user sees the error before the handler continues — code after `ShowError` in the same block is intentionally skipped. A `try`/`finally` around it still runs the `finally`, but the post-`ShowError` code does not run. See `common-pitfalls.md`.

- **`Where` on a cached controller persists across calls.** Setting `Where` in `Run` on a child controller the parent reuses via `RegisterCachedController` leaves the previous filter in place on the next call. Either call `Where.Clear()` first, or set `Where` from the parent's `OnEnterRow`. See `cached-and-keepviewvisible.md` and `subforms.md`.

- **The `Compatible*` controls exist to serve forms that already exist.** `CompatibleForm`, `CompatibleGrid`, `CompatibleTextBox`, `V9CompatibleDefaultTable` and friends reproduce the geometry of an older Magic client so an existing screen keeps its layout. **A new screen never uses them** — it uses `Shared.Theme.Controls.Form` / `Grid` / `TextBox`, which is what the VS item template targets. Relatedly, a migrated `.Designer.cs` is generated output describing one specific screen, not a template: copying part of one into a new view risks mixing the two families and leaving the coordinate system inconsistent. See `new-screens.md`.

## Training: ask about experience first

When the skill is started on its own (`/firefly-migrated-code` with no other request), or someone asks to learn Firefly, treat it as the start of training. Before teaching anything, ask one multiple-choice question with the `AskUserQuestion` tool, so the trainee can click the answer (if that tool isn't available, ask in chat with a numbered list). Question: "What do you already know?" Options, exactly these three:

1. I know Magic and .NET
2. I only know Magic
3. I only know .NET

Wait for the answer, then adapt:
- **Magic and .NET:** keep explanations short and focus on how Magic concepts map to the migrated C# classes.
- **Only Magic:** explain each C# and Visual Studio concept when it first appears, and compare it to the Magic equivalent.
- **Only .NET:** skip C# basics, and explain each Magic concept the migrated code relies on when it first appears.
- **Neither** (typed as a free answer): explain both sides from the beginning.

Then start with the first lesson of the Developer Guide, give one small exercise at a time, and check the trainee's work before moving on. Don't ask again if the trainee already answered in this conversation or says which lesson they are continuing from. Skip the question when the request is a concrete task, such as explaining or changing a file.

## Training: always say which solution to open

In the Northwind training, `Northwind.sln` (Standard) contains only `Northwind`, `ENV`, `NorthwindBase` and `NorthwindInterfaces`. The module projects (`Northwind.Customers`, `Northwind.Products`, `Northwind.Orders`) exist only in `Northwind Full.sln`. Whenever you send a trainee to a file, class, or exercise, check which project it lives in: if it is NOT one of the four above (e.g. `ShowProducts`, `ShowOrders`, `ShowCustomers`), explicitly tell them to **open `Northwind Full.sln`** (or add that project to `Northwind.sln`) *before* asking them to look at it. Otherwise they only see the interface (e.g. `IShowProducts`) and cannot find the class. Say it in the same message as the instruction, not afterward.

## Training: only use concepts already taught

When walking a trainee through the Developer Guide, follow its order and use only concepts they have already covered. Don't put an untaught concept (e.g. `Columns.Add`, `From`, `OrderBy`, `BindValue`, handlers) in an exercise, hint or question. If one appears in code you are explaining (e.g. `ShowProducts`), name it, give a one-line meaning, and say which later section teaches it, e.g. "covered in Getting Data From the Database". Keep questions and experiments to things taught so far. If the trainee points out you went ahead, acknowledge it plainly and drop the question.

## Training: where to put the trainee's code

The guide's exercises use a **flat `Exercises` folder in the `Northwind` project** (created in step 6 of the "Getting data" exercise; namespace `Northwind.Exercises`), with sub-folders only where an exercise asks for one (e.g. `SelectionList`, `KeepViewVisibleAfterExit`) or a folder in another project for cross-project exercises. The only exception is the first article "Creating a simple screen" and its follow-up demos: they use `Training\SimpleScreen`, but the article never tells the trainee to create those folders. The names appear only in its menu-call code sample (`new Training.SimpleScreen.ShowOrders().Run();`). So: for the first demo, say explicitly to create `Training` and then `SimpleScreen`; from the "Getting data" exercise on, say to create `Exercises` and put the controllers directly in it. Don't invent other folders (e.g. `Training\SummaryExercise`).

## Training: relations, sort and `Reversed`

The guide's `more-on-relation.html` now explains that a relation's sort and `Reversed` matter only when the relation can match several rows (its Shippers example is many-to-one, so they change nothing there, and it gives "the customer's last order" as the real case). Don't give an exercise that asks the trainee to observe an effect on a many-to-one relation; use the customer's-last-order case for relation-ordering exercises.

## Training: `Message` errors vs warnings

In `OnSavingRow` (and similar), **errors stop the flow, warnings only inform**. `Message.ShowError` and `Message.ShowErrorInStatusBar` abort the save: the row stays and the user can't move on until the value is fixed. `Message.ShowWarning` and `Message.ShowWarningInStatusBar` just inform: the user can continue and the row saves. This was confirmed by a trainee running it. State it up front when teaching the `Message` class; don't present it as uncertain or ask the trainee to discover it. (The guide's Message Class article itself doesn't say this.)

## Training: Extract Method exercises, statement vs expression

When asking a trainee to "extract the check" into a method with a return value, say explicitly to **select only the condition inside the `if ( )`**, not the whole `if` statement. Extracting a statement gives a `void` method (no `return`); extracting an expression gives a value-returning method (`bool` + `return`). A trainee who extracted the whole `if` got `void` because my wording was ambiguous. Also give the expected result code up front.

## Training: show complete code fragments

When explaining a snippet to a trainee, never mention a variable or member (e.g. `start.EndOfYear`) without showing where it's declared. Show the full lines from the guide (including `var start = new Date(...)`), and say in one line what `var` or any other C# keyword means if it hasn't been taught yet.

## Training: check what the trainee already has before each exercise

Every column, table, class or control an exercise uses must either already exist in the trainee's code or be added by an explicit step in that exercise. Before writing the exercise, **read the trainee's actual files** (entity, controller, view `.Designer.cs`) and compare them with every name the exercise mentions. Don't rely on what you think you told them. This matters most when a section is split into parts or a guide exercise is moved to another screen. Two real misses: an index on `Students.FirstName` when only `Id` and `LastName` had been given, and binding the color of a `Freight` textbox that wasn't in the grid.

For the `Students` entity, give all three columns from the start: `Id`, `LastName`, `FirstName` (the guide adds the names in `using-snippet-to-add-column.html`; the index and type articles depend on them).

When an exercise adds a column to an entity whose table already exists, also say how to update the table: for practice data, Drop Table and Create Table in the Entities tool, which deletes its rows.

## Training: let the trainee see when Firefly calls their code

Much of Firefly works by calling the trainee's code for them, which is hard to grasp from an explanation alone. When the trainee does not understand when or why their code runs (they ask, are surprised by a result, or expected something else), add a short step, "see when Firefly calls your method", that writes a line to Visual Studio's Output window. Use it readily in that case, since a trainee found it very helpful, but don't add it to every exercise when things are already clear. Good places: a method passed to `BindValue`, a method bound to a control's data or color, life-cycle methods (`OnStart`, `OnEnterRow`, `OnSavingRow`), and later handlers and business processes.

```csharp
public Date GetEndOfMonthOfFromDate()
{
    System.Diagnostics.Debug.WriteLine("Calculating ToDate");
    return FromDate.EndOfMonth;
}
```

- Say how to see it: run with **F5** (not Ctrl+F5) in the Debug configuration, then **View > Output**.
- Say what to do on the screen and what to look for, e.g. "change `FromDate` and press Tab: the line appears again, although your code never calls the method".
- In code that runs per row, include a value that identifies the row, e.g. `Debug.WriteLine("Entering order " + Orders.OrderID)`.
- Don't promise an exact number of calls unless you have checked it; Firefly may call a method more often than expected.
- A one-line lambda needs `{ }` and `return` before a `Debug.WriteLine` can be added. Show the full multi-line form.
- Keep it to one such step at a time, and tell the trainee to remove the line afterwards.

## Training: exercises with fixed dates

The guide's date exercises assume the classic Northwind dates (1996-1997). If a trainee gets an empty grid after a date filter and their code is correct, check the actual date range in their database (e.g. `select min(OrderDate), max(OrderDate) from Orders` via `sqlcmd`) before assuming a code error. One trainee's database had every date shifted +26 years; that is specific to that database, not a general rule, so don't tell trainees to shift dates without checking.

## `Title` vs the view's `Text`

Controller `Title = "..."` is the program's **name/identity** (the original Magic task name), used by `Prog()`, logs and some messages (e.g. `UserMethods` returns `task.Title`). It does **not** set the window caption. The caption the user sees is the **view's `Text`** (in the `.Designer.cs`, `this.Text = "..."`, or via the VS Properties window). When a trainee wants to change what the window shows, change `Text` in the view; leave `Title` alone. Never suggest `Title` as a way to change the visible caption. If unsure how a framework property behaves, check ENV source/references before proposing it as an experiment.

## Reading the traceability comments

Migrated classes carry `///` summary comments such as `Show Products(P#4)` and remarks such as `Last change before Migration: 28/10/2013 22:01:15`. These are **traceability markers back to the original Magic application**: the program name and number (`P#4`) are the actual Magic program name and number, so a developer can find the program in Magic and compare it with the .NET code. The number in `ApplicationPrograms` (`Add(4, "Show Products", …)`) is the same Magic program number, and table numbers in `ApplicationEntities` are likewise the Magic data source numbers. The "Last change before Migration" date is when the program was last edited in Magic. When explaining these comments to a reader, say this — don't describe `P#4` merely as "matching ApplicationPrograms".

## Explaining migrated code to a reader

For larger files with meaningful structural complexity — a multi-thousand-line workflow controller, a deep inner-class hierarchy, a multi-stage report pipeline — an HTML report with embedded Mermaid diagrams is a strong default deliverable: a high-level diagram of how the file fits into the application, the inner-class tree, a sequence diagram of the main execution path, the data model, and the list of user-visible actions. Match the depth to the file: a small utility doesn't need diagrams; a large workflow controller benefits from them. Write the report in the user's language and respect its directionality in the HTML (`dir="rtl"` for Hebrew, etc.); when a class or column has a transliterated identifier, pair it with the natural-language label from its `Title` or `///` comment so the reader sees both.

Keep the report focused on the file itself — its purpose, structure, data flow, and how it's used. The reader is trying to understand the code in front of them, so meta-context about how the codebase was produced (the migration tool, the source language, the customer's ownership of the source) belongs in the skill's framing for you as the author, not in the deliverable for the reader. A passing one-line mention of where the code sits in the solution is plenty; anything beyond that is off-topic for a file review.

**Always include the validations.** Business rules encoded in the code — required fields, range checks, cross-field conditions, password gates on destructive operations, "you can't close a shipment that's already closed," "delete needs a reason," and so on — are some of the most valuable content in a report. They tell the reader what the system actually enforces, which is often the part hardest to reconstruct from a UI walk-through. Look for them in: `Handlers.Add(ControlVerification, …)` / `Handlers.Add(TaskVerification, …)`, `Handlers.Add(Validate, …)`, `Message.ShowError(...)` calls, conditional `flow.Abort()` calls, `OnSavingRow` returning `false`, password prompts (`Message.Question(...)` gating an action), and `if (... ) { flow.Abort(); }` patterns inside event handlers. Dedicate a section of the report to them — a clear table of "what action / what is checked / what the user sees if it fails" reads well and is often the part the reader bookmarks.

### Don't attribute design choices to "Magic conventions"

When explaining migrated code, describe **what the code does** — do not speculate that a pattern is "the traditional way Magic uniPaaS works" or "standard Magic behavior." Specific design choices (building a temp table before display, intermediate caching, two-stage queries, particular naming, particular control flow, how deeply the workflow is split into sub-tasks) are the **original developer's preferences**. Magic is a development environment; it doesn't impose those patterns. Firefly Migration translates the code faithfully but does not invent or normalize patterns either.

A real correction from the field: an HTML report once claimed "the multi-stage build into `ShilttMshlochimZmni` is the traditional Magic uniPaaS behavior." That was wrong — it's a preference of the original developer, not a traditional Magic behavior.

**How to apply:**
- Describe the pattern: "this controller builds a temp table first, then displays from it."
- Optionally describe **observable benefits** in the code: "this lets the display screen mark/sort rows without touching the main shipments table."
- Do **not** add "this is standard Magic practice" / "Magic developers traditionally do X" / "this is how uniPaaS works" / "typical of Magic-migrated programs" / "this is the structure of migrated code" — unless you can cite an actual Magic feature that mandates it (a real platform constraint, not a stylistic preference).
- Separate two things carefully when reviewing migrated code:
  - **Migration-tool output** (mechanical mapping rule, true for every Firefly-migrated file): every Magic sub-task becomes a nested C# class, base classes are `UIControllerBase`/`FlowUIControllerBase`/`BusinessProcessBase`, `#region` blocks for `Models`/`Parameters`/`Columns`/etc., `Title = "..."` from the Magic task name. These are fair to describe as "how Firefly Migration translates Magic."
  - **Developer choices in this app's logic** (not a Magic/migration convention): use of intermediate/temp tables, specific caching strategies, particular ways of splitting work into sub-tasks, the **depth and shape of the task tree** (deep task nesting was considered bad practice in Magic too — so a deeply nested inner-class hierarchy reflects one developer's structural choice, not a Magic norm), column naming, flow structure. Describe them as choices in *this* program, not as "what migrated code looks like" or "how Magic developers work."
- Real Magic conventions worth citing when relevant: prefix conventions (`pi_` input parameter, `vL_` local variable, Hebrew `p_`/`m_`/`v_`), the Online/Logic/Report task split, the U cabinet for user methods.
- When unsure whether something is a platform convention or a developer preference, default to describing the code without claiming "this is the Magic way" or "this is typical for migrated programs."

**Mermaid quoting pitfall.** A bare `"` inside a node label breaks the parser, because Mermaid reads it as a string terminator — and the failure mode is the whole diagram silently rendering as a syntax-error box. This bites especially in Hebrew/RTL reports where labels often quote a UI string like `המשתמש לוחץ "מחיקה"`. Either drop the inner quotes, swap them for single quotes, or wrap the entire label in double quotes so Mermaid parses it as one quoted string: `Start(["המשתמש לוחץ 'מחיקה'"])`. The same rule applies to `<`, `>`, `(`, `)`, and `#` inside labels — wrap the label in `"..."` when it contains punctuation Mermaid would otherwise interpret as syntax.

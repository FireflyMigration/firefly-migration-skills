# Writing a New Screen

## When to read this

The task is to **add a new screen** to a migrated solution — a new `UIController` and its view — rather than read or modify an existing migrated one. Also read this before hand-writing any `.Designer.cs`, and before deciding which control family a new form should use.

If instead you are trying to understand a view that came out of the migration, you want [uicontroller-properties-events.md](uicontroller-properties-events.md).

## The two paths

There is a Visual Studio item template that generates the whole controller/view pair, and a wizard that fills the grid. **If you are a developer at a keyboard, use them** — the workflow is documented in the training guide and is the house method:

`10-Developer-Guide/15-UI-Controller/10_Creating-a-simple-screen.md` and `.../30_Getting-Data-From-The-Database/index.md`

1. Right-click the project → **Add** → **New Folder**.
2. Right-click the folder → **Add** → **New Item** → **Templates** → **UIController**, name it.
   Two files appear: the controller and its view.
3. Declare the table on the controller: `public readonly Models.Orders Orders = new Models.Orders();`
4. Set `From = Orders;` in the constructor.
5. **Build the project.** The designer cannot see the columns until the assembly exists.
6. From `OnLoad`, F12 on the view type to open the Form Designer.
7. Right-click the form → **Setup Toolbox** → adds the migrated controls to the VS toolbox.
8. Drag a **Grid** onto the form, then use the **Column Wizard** (the small arrow at the grid's right edge) to pick columns from the controller and its models.
9. Add a menu entry that calls `new Folder.ClassName().Run()`.

**An agent without the Visual Studio designer cannot do any of that** — not the item template, not Setup Toolbox, not the Column Wizard. In that case hand-author the files to match what the template and wizard would have produced. The rest of this document is that baseline. It is transcribed from the template repository, not reverse-engineered from a sample screen:

<https://github.com/FireflyMigration/VisualStudioTemplates2022> → `UIController/`

## The template baseline

The template is four files — `Controller.cs`, `View.cs`, `View.designer.cs`, `View.resx` — with `$rootnamespace$` and `$safeitemname$` substituted. For a controller named `DemoOrders` added to a `Demo` folder in the `Northwind` project, `$rootnamespace$` is `Northwind.Demo` and `$safeitemname$` is `DemoOrders`.

Note the layout that falls out of those substitutions: the controller sits in the folder, the view goes in a `Views` subfolder **next to the controller**, and the view's namespace is `<controller namespace>.Views`. The file is `Foo.View.cs`, the class inside it is `FooView`.

```
Demo/
  DemoOrders.cs                     namespace Northwind.Demo
  Views/
    DemoOrders.View.cs              namespace Northwind.Demo.Views, class DemoOrdersView
    DemoOrders.View.Designer.cs
    DemoOrders.View.resx
```

### Controller

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.Drawing;
using Firefly.Box;
using ENV;
using ENV.Data;

namespace Northwind.Demo
{
    public class DemoOrders : UIControllerBase
    {
        public readonly Models.Orders Orders = new Models.Orders();

        public DemoOrders()
        {
            From = Orders;
        }

        public void Run()
        {
            Execute();
        }

        protected override void OnLoad()
        {
            View = () => new Views.DemoOrdersView(this);
        }
    }
}
```

The entity field and the `From =` line are the only two things the tutorial has you add; everything else is template output. `internal` works as well as `public` for both the class and the field — use whichever matches the surrounding code.

That is the whole controller. A new screen does **not** need `Columns.Add(...)` — binding a control's `Data` to an entity column in the view is what puts the column in the data view. The `Columns.Add` blocks in migrated controllers are Magic dataview definitions carried across by the migration, not a requirement of the framework.

### View

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using Firefly.Box;
using Firefly.Box.UI.Advanced;
using ENV;
using ENV.Data;

namespace Northwind.Demo.Views
{
    partial class DemoOrdersView : Shared.Theme.Controls.Form
    {
        DemoOrders _controller;
        public DemoOrdersView(DemoOrders controller)
        {
            _controller = controller;
            InitializeComponent();
        }
    }
}
```

### View designer

The template's `InitializeComponent` is nearly empty — this is the skeleton the Column Wizard then fills:

```csharp
namespace Northwind.Demo.Views
{
    partial class DemoOrdersView
    {
        private System.ComponentModel.IContainer components = null;

        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form Designer generated code

        private void InitializeComponent()
        {
            this.SuspendLayout();
            //
            // DemoOrdersView
            //
            this.AllowDrop = false;
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(631, 431);
            this.Text = "DemoOrders";
            this.ResumeLayout(false);
        }

        #endregion
    }
}
```

## Do not set the scale properties

`ENV.UI.Form` exposes four properties that convert design coordinates to pixels:

```csharp
double _horizontalScale = 1, _verticalScale = 1,
       _horizontalExpressionFactor = 1, _verticalExpressionFactor = 1;
```

All four default to **1**, and the template never assigns them. A hand-authored view should **leave them alone** — the coordinates in the designer file are then plain pixels. (You will see all four written as `1D` in designer files that VS has round-tripped; that is serialization noise, not something anyone typed.)

They matter because a migrated view may set them, to values that encode the geometry of the original Magic screen. In the Northwind sample the migrated views carry `HorizontalScale = 5` / `HorizontalExpressionFactor = 4` and `VerticalScale = 13` / `VerticalExpressionFactor = 8`. **The four move as a set.** Copying some of them into a new view, or copying them without the matching control family and coordinates, produces a form whose two axes disagree.

## Two control families

Solutions carry two parallel sets of view controls, and the rule is simple:

- `Shared.Theme.Controls.Form` / `Grid` / `GridColumn` / `TextBox` / `Button` — the ordinary controls, and what the item template targets. **Use these for every new screen.**
- `CompatibleForm`, `CompatibleGrid`, `CompatibleGridColumn`, `CompatibleTextBox`, and models such as `Views.Controls.V9CompatibleDefaultTable` — **these exist to serve forms that already exist.** They reproduce the geometry of an older Magic client so a migrated screen keeps its original layout. **Never use them for a new screen.**

Control **models** under `Views/Controls` — `OK`, `Close` and friends — derive from the ordinary `Shared.Theme.Controls.Button`, so they drop into a new form without trouble. See [uicontroller-properties-events.md](uicontroller-properties-events.md) for what a control model is.

## Never start from a migrated `.Designer.cs`

A migrated designer file is generated output describing one specific original screen. It is not a template, and copying part of one into a new view is how you end up with a mismatched coordinate system, possibly a compatibility-family grid you did not intend, and hand-guessed geometry. Start from the template baseline above and add controls to it.

One symptom worth recognising, because it is easy to misread as a data problem: a form whose header band and row heights are wildly too large, with grid columns not lining up over their data. That is a geometry mismatch in the view, not anything wrong with the controller or the query.

## Filling the grid by hand

This is what the Column Wizard generates — one `GridColumn` per column, each holding one `TextBox` whose `Data` points at the entity column:

```csharp
// fields
private Shared.Theme.Controls.Grid grid1;
private Shared.Theme.Controls.GridColumn gcOrderID;
private Shared.Theme.Controls.TextBox txtOrderID;

// in InitializeComponent
this.grid1.Controls.Add(this.gcOrderID);
this.grid1.Location = new System.Drawing.Point(12, 12);
this.grid1.Size = new System.Drawing.Size(400, 360);

this.gcOrderID.Controls.Add(this.txtOrderID);
this.gcOrderID.Text = "Order ID";
this.gcOrderID.Width = 85;

this.txtOrderID.AdvancedAnchor = new Firefly.Box.UI.AdvancedAnchor(0, 100, 0, 100);
this.txtOrderID.Location = new System.Drawing.Point(2, 1);
this.txtOrderID.Size = new System.Drawing.Size(79, 18);
this.txtOrderID.Style = Firefly.Box.UI.ControlStyle.Flat;
this.txtOrderID.Alignment = System.Drawing.ContentAlignment.MiddleRight;   // numerics
this.txtOrderID.Data = this._controller.Orders.OrderID;
```

Points that are easy to get wrong:

- Each `GridColumn` needs `SuspendLayout()` / `ResumeLayout(false)` alongside the grid's own.
- The `TextBox` is a few pixels narrower than its `GridColumn` (`Width - 6` is a reasonable default).
- Right-align numeric columns; leave text left-aligned.
- Add the grid and buttons to the form in `Controls.Add` order, and size `ClientSize` to fit them with a consistent margin.
- `RaiseClickBeforeFocusChange = true` on buttons, so a click registers before focus leaves the grid cell.

To size columns from the data rather than by hand, `ResizeToFit` / `ResizeToFitContent` are available — see the *Stop designing forms* recipe in [cookbook.md](cookbook.md).

## Register the files in the project

Migrated `.csproj` files are the old explicit-include format: **every file is listed**, and a new `.cs` is invisible to the build until it has an entry. Visual Studio maintains this when you add files through it; hand-created files must be added by hand.

```xml
<Compile Include="Demo\DemoOrders.cs" />
<Compile Include="Demo\Views\DemoOrders.View.cs">
  <SubType>Form</SubType>
</Compile>
<Compile Include="Demo\Views\DemoOrders.View.Designer.cs">
  <DependentUpon>DemoOrders.View.cs</DependentUpon>
</Compile>
...
<EmbeddedResource Include="Demo\Views\DemoOrders.View.resx">
  <DependentUpon>DemoOrders.View.cs</DependentUpon>
</EmbeddedResource>
```

Note also that folder names are capitalised by convention, and that on Windows `mkdir Demo` will **not** rename an existing `demo` — a case-only rename needs a two-step move through a temporary name.

## Verify it on screen

A new screen is not done when it compiles. Build, run the application, open the screen, and look at it — geometry problems in a view produce a clean compile and a broken window. If you cannot open it yourself, ask someone to run it and send a screenshot before reporting the work as finished.

## Alternatives to designing a form at all

For an internal utility, a parameter dialog, or a quick admin screen, a designed form may be more than you need. `ENV.UI.GridView`, `ENV.UI.FormView` and `ENV.UI.FormBuilder` build a screen from a column list with no designer file at all:

```csharp
View = () => new ENV.UI.GridView(Orders.OrderID, Orders.OrderDate, Orders.CustomerID, Orders.ShipVia);
```

Prefer a designed form for screens that ship in the application alongside migrated ones, where matching the surrounding look matters. See the *Automatic Views* recipes in [cookbook.md](cookbook.md).

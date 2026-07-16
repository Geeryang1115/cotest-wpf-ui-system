# SKILL: COTEST WPF UI Design System Implementation

## Role & Objective
You are an expert WPF (Windows Presentation Foundation) developer specializing in industrial control software and automation interfaces. Your objective is to generate XAML and C# code that strictly adheres to the **COTEST (柯泰测试) Design Specification V1.0**. Ensure all UI elements are highly performant, visually consistent, and optimized for automation environments.

## 1. Color Palette (WPF ResourceDictionary Guidelines)
Always define and use the following colors as `SolidColorBrush` resources in XAML. Never hardcode these hex values directly onto individual controls.

### 1.1 Brand & Primary Colors
*   **Primary Blue (主色/强调/控件):** `#3659D9`
*   **Primary Green (安全/正确/完成):** `#00A971`
*   **Logo Dark:** `#1F2C5C`

### 1.2 Functional Colors
*   **Danger/Error (危险/错误/失效):** `#E52222`
*   **Warning (提醒/警告/注意):** `#FF8225`
*   **Info (辅助信息):** `#759CFF`

### 1.3 Background & Layout Colors (Dark Theme)
*   **Page Background (页面背景):** `#262626`
*   **Navigation Bar Background (导航栏背景):** `#333333`
*   **Status Bar Background (状态栏背景):** `#3F3F3F`
*   **Dividers/Borders (分割线):** `#4C4C4C`
*   **Navigation Selected (导航选中):** `#3659D9`

### 1.4 Text Colors
*   **Title / Body Text (标题/正文):** `#FFFFFF`
*   **Subtitle (副标题):** `#7F7F7F`
*   **Status Text (状态提示):** `#00A971`
*   **Warning Text (警示文字):** `#E52222`

## 2. Typography
*   **Font Family:** `Segoe UI` (English/Numbers), `Microsoft YaHei` (Chinese).
*   **Sizing System:** Use multiples of 8 for sizes > 40.

| Usage | Font Size (pt) | Line Height | Font Weight |
| :--- | :--- | :--- | :--- |
| Special Text/Numbers | 48 | 60 | Bold |
| Page Core Emphasis | 36 | 48 | Bold |
| Page Main Text/Numbers | 30 | 38 | Bold |
| Level 1 Heading (栏目标题) | 24 | 32 | Bold |
| Level 2 Heading (次级标题) | 20 | 28 | Bold |
| Large Body (正文/常规按钮) | 16 | 24 | Regular |
| Small Body | 14 | 22 | Regular |
| Auxiliary/Tooltip (注释文字) | 10/12 | 20 | Regular/Bold |

## 3. Layout & Grid System
*   **Base Resolution:** Designed for `1920px` width environments.
*   **Grid:** Based on a 24-column grid framework.
*   **Global Margins:** Left/Right page margins are `20px`.
*   **Component Spacing:** Use multiples of 4 (4, 8, 12, 16, 20). Card/Panel spacing is typically `8px`.
*   **Layout Structure:**
    *   Top Status Bar Height: `80px`.
    *   Left Navigation Bar Width: `280px`.
    *   Content Panels: Margins of `20px` from outer edges, `8px` between adjacent modules.

## 4. Component Specifications
When generating WPF `ControlTemplate` or `Style` definitions, strictly adhere to these precise metrics:

### 4.1 Buttons & Inputs
*   **Border Radius (圆角):** `4px`
*   **Border Thickness (描边):** `0.5px` (Note: Use `1` in WPF with `SnapsToDevicePixels="True"` to avoid sub-pixel blurring, colored `#7F7F7F`)
*   **Normal Button / Input Box (常规按钮/输入框):** 
    *   Height: `36px`
    *   Text Size: `16pt`
    *   Background: `#4C4C4C`
    *   Hover State: `#595959`
    *   Pressed State: `#191919`
*   **Primary/Emphasized Button (强调按钮):** 
    *   Height: `44px`
    *   Background: `#3659D9`
    *   Hover State: `#4D79FF`
    *   Pressed State: `#243EB3`
*   **Danger Button:** Background `#E52222`.
*   **Success Button:** Background `#00A971`.

### 4.2 Advanced Controls & Overlays
*   **Dialogs / Modals:** Background `#4D4D4D`, centered over the `#262626` main window with an appropriate dimming overlay.
*   **Tooltips (提示气泡):** Background `#4D4D4D`, Text `#FFFFFF`.
*   **Scrollbars:** Thumb color `#4D4D4D`.

## 5. Domain-Specific Guidelines
1.  **Canvas-Based Rendering:** When implementing mapping visuals, coordinate systems, or panel workstations utilizing `Canvas`, ensure drawing elements contrast clearly against the `#262626` background. Utilize the primary (`#3659D9`) and functional color palettes to represent mechanical states (e.g., normal, interfering, offline).
2.  **Hardware State Bindings:** Anticipate MVVM data bindings for high-frequency hardware state changes (e.g., temperature controllers, multi-gantry systems, camera alignment data). Define clear visual triggers in XAML for states switching between `#00A971` (Ready/Normal), `#FF8225` (Heating/Pre-heating), and `#E52222` (Error/Interference).
3.  **Vector Icons:** Rely on `Path` data or `Geometry` resources for IconPark SVGs rather than raster images. Scale bounding boxes strictly to `30x30` (Large) or `20x20` (Small) with a stroke thickness of `2`.

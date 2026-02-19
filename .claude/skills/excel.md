# Excel Conversion Skill

Convert uploaded documents into Excel (.xlsx) spreadsheets.

## Instructions

When the user uploads a document and requests an Excel conversion, follow these steps:

1. **Read the uploaded document** and understand its structure and content.
2. **Install dependencies** if not already available:
   ```bash
   pip install openpyxl
   ```
3. **Create a Python script** that generates an `.xlsx` file from the document content using the `openpyxl` library.
4. **Structure the spreadsheet** as follows:
   - Use the first row as a header row with bold formatting
   - Organize data into logical columns
   - Create separate sheets for distinct sections if appropriate
   - Auto-adjust column widths for readability
5. **Apply basic formatting**:
   - Bold headers with background color (light blue)
   - Borders around data cells
   - Appropriate number/date formatting where applicable
   - Freeze the header row for easy scrolling
6. **Run the script** to generate the `.xlsx` file in the current working directory.
7. **Report** the output file path to the user.

## Conversion Guidelines

- Tables in the source document should map directly to Excel tables
- Lists should be converted to rows
- Hierarchical data should use indentation or separate columns
- If the document contains multiple distinct tables, create separate sheets
- Use the document filename (without extension) as the workbook/sheet name
- Preserve numerical data as numbers (not strings)

## Example Script Structure

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side

wb = Workbook()
ws = wb.active
ws.title = "Sheet1"

# Header formatting
header_font = Font(bold=True, size=11)
header_fill = PatternFill(start_color="D6EAF8", end_color="D6EAF8", fill_type="solid")
thin_border = Border(
    left=Side(style="thin"),
    right=Side(style="thin"),
    top=Side(style="thin"),
    bottom=Side(style="thin"),
)

# Write headers
headers = ["Column A", "Column B", "Column C"]
for col, header in enumerate(headers, 1):
    cell = ws.cell(row=1, column=col, value=header)
    cell.font = header_font
    cell.fill = header_fill
    cell.border = thin_border

# Write data rows
data = [
    ["Value 1", "Value 2", "Value 3"],
]
for row_idx, row_data in enumerate(data, 2):
    for col_idx, value in enumerate(row_data, 1):
        cell = ws.cell(row=row_idx, column=col_idx, value=value)
        cell.border = thin_border

# Freeze header row
ws.freeze_panes = "A2"

# Auto-adjust column widths
for col in ws.columns:
    max_length = max(len(str(cell.value or "")) for cell in col)
    ws.column_dimensions[col[0].column_letter].width = max_length + 2

wb.save("output.xlsx")
```

# PowerPoint Conversion Skill

Convert uploaded documents into PowerPoint (.pptx) presentations.

## Instructions

When the user uploads a document and requests a PowerPoint conversion, follow these steps:

1. **Read the uploaded document** and understand its structure and content.
2. **Install dependencies** if not already available:
   ```bash
   pip install python-pptx
   ```
3. **Create a Python script** that generates a `.pptx` file from the document content using the `python-pptx` library.
4. **Structure the presentation** as follows:
   - Title slide with the document title
   - One slide per major section or heading
   - Bullet points for key content under each section
   - Keep text concise and presentation-friendly (avoid long paragraphs)
5. **Apply basic formatting**:
   - Use a clean, professional layout
   - Set appropriate font sizes (title: 28pt+, body: 18-24pt)
   - Use bullet points for lists
   - Add slide numbers
6. **Run the script** to generate the `.pptx` file in the current working directory.
7. **Report** the output file path to the user.

## Conversion Guidelines

- Tables in the source document should be converted to PowerPoint tables
- If the document has images referenced, note them as placeholders
- Long content should be split across multiple slides
- Maintain the hierarchical structure of the original document
- Use the document filename (without extension) as the presentation title

## Example Script Structure

```python
from pptx import Presentation
from pptx.util import Inches, Pt
from pptx.enum.text import PP_ALIGN

prs = Presentation()

# Title slide
slide_layout = prs.slide_layouts[0]
slide = prs.slides.add_slide(slide_layout)
title = slide.shapes.title
title.text = "Document Title"

# Content slides
slide_layout = prs.slide_layouts[1]
slide = prs.slides.add_slide(slide_layout)
title = slide.shapes.title
title.text = "Section Title"
body = slide.placeholders[1]
tf = body.text_frame
tf.text = "Key point 1"
p = tf.add_paragraph()
p.text = "Key point 2"

prs.save("output.pptx")
```

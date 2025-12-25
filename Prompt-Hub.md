### Objective:

1. To be able to type, save and copy prompts from a chrome extension

### Feature:

1. The extension must display sample prompts that the user can copy

Example formats (make sure to add a copy button beside the prompt):

1. You are a [ROLE]. Here is the [CONTEXT/BACKGROUND].
Based on the above, [DIRECTIVE/TASK].
Please respond using [FORMAT/CONSTRAINTS].

1. Examples:
Input: ...
Output: ...
Role: ...
Task: ...
Requirements: ...
Output Format: ...

1. As a user I need to be able to type or paste any prompt and upon hitting enter the prompt is stored in a table
2. For a each prompt, I need to:
    1. Set heading (up to 15 words heading)
    2. Type/paste prompt
    3. Copy button
3. UX description:
    1. Prompt buddy (stylized characters)
    2. Example prompts mentioned above that can be copied (similar to code copy)
    3. A simple chat interface where I can type the heading and prompt 
    4. Upon clicking send, it is stored in the table with existing prompts
    5. I can copy and rearrange the table as I wish
    6. I can fuzzy search on the table
4. Every new user must be able to view these 8 example prompts:

**1. Extract Strategic Insights**

"Act like a strategy consultant. Identify the 5 most valuable insights and explain what decisions each one informs."

AI becomes your McKinsey analyst.

**2. Turn Information Into Action**

"Translate this into a 5-step plan with clear owners, quick wins, and measurable results."

AI becomes your project manager.

**3. Surface Hidden Assumptions**

"Reveal the unstated assumptions or blind spots shaping this argument - and what changes if they're wrong."

AI becomes your devil's advocate.

**4. Compare Opposing Views**

"Map this idea against two competing perspectives. Show where they align, where they differ, and which context fits each."

AI becomes your debate moderator.

**5. Distill for a Specific Role**

"Filter this through the lens of a [role]:

- Marketer → What drives reach or conversion
- Founder → What affects cash flow or growth
- Analyst → What changes the metrics"

AI becomes your specialist advisor.

**6. Build a Reusable Model**

"Extract the repeatable framework hidden in this text. Label each stage, its input, and output."

AI becomes your systems architect.

**7. Extract Contrarian Takeaways**

"Find insights that would challenge smart peers - still credible, but unexpected. Write each as a sharp one-liner."

AI becomes your thought provocateur.

**8. Identify Leverage Points**

"Highlight the 3 leverage points where small actions could create outsized results. Explain why each one matters."

Stylistic inspiration superhuman E-mail like UX:

![image.png](attachment:128c6709-d001-4866-a89b-d830f2eec7c1:image.png)

# **Prompt Buddy - Technical Specification & Implementation Plan**

## **Technical Specification**

### **Architecture Overview**

- **Frontend**: Chrome Extension (React + TypeScript + Tailwind CSS)
- **Database**: Bolt Database (PostgreSQL)
- **Authentication**: Bolt Database Auth (email/password for syncing across devices)

### **Database Schema**

**Tables:**

1. **prompts**
    - id (uuid, primary key)
    - user_id (uuid, references auth.users)
    - heading (text, max 15 words)
    - prompt_text (text)
    - is_default (boolean) - marks example prompts
    - sort_order (integer) - for custom ordering
    - created_at (timestamp)
    - updated_at (timestamp)

### **Core Features**

1. **Sample Prompts Display**
    - 8 pre-populated example prompts
    - Each with copy button
    - Styled like code blocks with copy functionality
2. **Prompt Management**
    - Add new prompts via chat-style interface
    - Edit/delete existing prompts
    - Reorder prompts (drag-and-drop)
    - Fuzzy search across headings and prompt text
3. **UI Components**
    - Header with "Prompt Buddy" branding
    - Example prompts section (collapsible)
    - Chat input interface (heading + prompt)
    - Prompts table/list view
    - Search bar

---

## **Implementation Plan**

### **Phase 1: Database Setup**

**Tasks:**

1. Create Bolt Database schema
2. Set up authentication
3. Create RLS policies
4. Seed default prompts

**Deliverables:**

- Migration file with schema
- RLS policies for user data isolation
- Seed data for 8 example prompts

---

### **Phase 2: Chrome Extension Structure**

**Tasks:**

1. Set up Chrome extension manifest
2. Create popup UI structure
3. Configure Bolt Database client
4. Set up authentication flow

**Deliverables:**

- manifest.json configuration
- Popup HTML/React structure
- Bolt Database connection

---

### **Phase 3: Core UI Components**

**Tasks:**

1. Build example prompts display section
2. Create copy-to-clipboard functionality
3. Build chat-style input interface
4. Create prompts table/list view

**Deliverables:**

- Example prompts component with copy buttons
- Input form for heading + prompt
- Prompts list component

---

### **Phase 4: Prompt Management Features**

**Tasks:**

1. Implement CRUD operations (Create, Read, Update, Delete)
2. Add fuzzy search functionality
3. Implement drag-and-drop reordering
4. Add real-time sync with Bolt Database

**Deliverables:**

- Full CRUD functionality
- Search implementation (using libraries like Fuse.js)
- Reorderable prompts list

---

### **Phase 5: Polish & Testing**

**Tasks:**

1. Add loading states
2. Error handling
3. Empty states
4. Responsive design
5. Cross-browser testing

**Deliverables:**

- Polished, production-ready extension
- Error handling for network issues
- User feedback for all actions
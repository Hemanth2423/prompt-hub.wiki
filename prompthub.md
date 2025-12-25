Objective:
To be able to type, save and copy prompts from a chrome extension
Feature:
The extension must display sample prompts that the user can copy
Example formats (make sure to add a copy button beside the prompt):

You are a [ROLE]. Here is the [CONTEXT/BACKGROUND]. Based on the above, [DIRECTIVE/TASK]. Please respond using [FORMAT/CONSTRAINTS].

Examples: Input: ... Output: ... Role: ... Task: ... Requirements: ... Output Format: ...

As a user I need to be able to type or paste any prompt and upon hitting enter the prompt is stored in a table

For a each prompt, I need to:

Set heading (up to 15 words heading)
Type/paste prompt
Copy button
UX description:

Prompt buddy (stylized characters)
Example prompts mentioned above that can be copied (similar to code copy)
A simple chat interface where I can type the heading and prompt
Upon clicking send, it is stored in the table with existing prompts
I can copy and rearrange the table as I wish
I can fuzzy search on the table
Every new user must be able to view these 8 example prompts:

1. Extract Strategic Insights

"Act like a strategy consultant. Identify the 5 most valuable insights and explain what decisions each one informs."

AI becomes your McKinsey analyst.

2. Turn Information Into Action

"Translate this into a 5-step plan with clear owners, quick wins, and measurable results."

AI becomes your project manager.

3. Surface Hidden Assumptions

"Reveal the unstated assumptions or blind spots shaping this argument - and what changes if they're wrong."

AI becomes your devil's advocate.

4. Compare Opposing Views

"Map this idea against two competing perspectives. Show where they align, where they differ, and which context fits each."

AI becomes your debate moderator.

5. Distill for a Specific Role

"Filter this through the lens of a [role]:

Marketer → What drives reach or conversion
Founder → What affects cash flow or growth
Analyst → What changes the metrics"
AI becomes your specialist advisor.

6. Build a Reusable Model

"Extract the repeatable framework hidden in this text. Label each stage, its input, and output."

AI becomes your systems architect.

7. Extract Contrarian Takeaways

"Find insights that would challenge smart peers - still credible, but unexpected. Write each as a sharp one-liner."

AI becomes your thought provocateur.

8. Identify Leverage Points

"Highlight the 3 leverage points where small actions could create outsized results. Explain why each one matters."

Stylistic inspiration superhuman E-mail like UX:

image.png

Prompt Buddy - Technical Specification & Implementation Plan
Technical Specification
Architecture Overview
Frontend: Chrome Extension (React + TypeScript + Tailwind CSS)
Database: Bolt Database (PostgreSQL)
Authentication: Bolt Database Auth (email/password for syncing across devices)
Database Schema
Tables:

prompts
id (uuid, primary key)
user_id (uuid, references auth.users)
heading (text, max 15 words)
prompt_text (text)
is_default (boolean) - marks example prompts
sort_order (integer) - for custom ordering
created_at (timestamp)
updated_at (timestamp)
Core Features
Sample Prompts Display
8 pre-populated example prompts
Each with copy button
Styled like code blocks with copy functionality
Prompt Management
Add new prompts via chat-style interface
Edit/delete existing prompts
Reorder prompts (drag-and-drop)
Fuzzy search across headings and prompt text
UI Components
Header with "Prompt Buddy" branding
Example prompts section (collapsible)
Chat input interface (heading + prompt)
Prompts table/list view
Search bar
Implementation Plan
Phase 1: Database Setup
Tasks:

Create Bolt Database schema
Set up authentication
Create RLS policies
Seed default prompts
Deliverables:

Migration file with schema
RLS policies for user data isolation
Seed data for 8 example prompts
Phase 2: Chrome Extension Structure
Tasks:

Set up Chrome extension manifest
Create popup UI structure
Configure Bolt Database client
Set up authentication flow
Deliverables:

manifest.json configuration
Popup HTML/React structure
Bolt Database connection
Phase 3: Core UI Components
Tasks:

Build example prompts display section
Create copy-to-clipboard functionality
Build chat-style input interface
Create prompts table/list view
Deliverables:

Example prompts component with copy buttons
Input form for heading + prompt
Prompts list component
Phase 4: Prompt Management Features
Tasks:

Implement CRUD operations (Create, Read, Update, Delete)
Add fuzzy search functionality
Implement drag-and-drop reordering
Add real-time sync with Bolt Database
Deliverables:

Full CRUD functionality
Search implementation (using libraries like Fuse.js)
Reorderable prompts list
Phase 5: Polish & Testing
Tasks:

Add loading states
Error handling
Empty states
Responsive design
Cross-browser testing
Deliverables:

Polished, production-ready extension
Error handling for network issues
User feedback for all actions
# Build Apps with Windsurf’s AI Coding Agents

This repository contains personal notes, projects, and learnings from the **[Build Apps with Windsurf’s AI Coding Agents](https://www.deeplearning.ai/short-courses/build-apps-with-windsurfs-ai-coding-agents/)** course, offered by **[DeepLearning.AI](https://www.deeplearning.ai/)** in collaboration with [WindSurf](https://www.windsurf.dev/).

## About This Course

AI-assisted Integrated Development Environments, or IDEs, make coding and development workflows faster, more efficient, and more fun.

Agentic tools like Windsurf are more than just code autocomplete—they are collaborative coding agents that help you break down complex applications, iterate efficiently, and generate code that spans multiple files. Using an AI coding agent effectively requires a new approach to prompting, iteration, and structuring development tasks.

In this course, you’ll learn the inner workings of coding agents and how to use Windsurf to code and build several applications.

In detail, you’ll:

  * Learn how to get started with Windsurf, and build your first app (a snake game) in a couple of minutes.
  * Look at the evolution of AI coding assistants, from simple code suggestions to agentic systems that collaborate with developers.
  * Use an AI agent to analyze and resolve issues in Javascript code, like debugging test issues and multi-file refactoring.
  * Learn mental models to understand how coding agents combine human-action tracking, tool integration, and context awareness in their agentic coding workflow.
  * Learn the challenges of code search and discovery of AI coding agents and how a multi-step retrieval approach helps overcome them.
  * Use Windsurf to analyze and understand a large, old codebase and update it to the latest versions of the frameworks and packages it uses.
  * Use Windsurf to build a Wikipedia data analysis app — retrieving, parsing, and analyzing word frequencies.
  * Enhance the performance of your Wikipedia app by adding caching and while doing so learn how to course-correct when the AI agent produces unexpected results.
  * Learn tips and tricks such as command, autocomplete, @mentions, and explain functionalities to maximize your interactions with the overall AI system as you build a full-stack app to visualize the data of your Wikipedia analysis app.
  * Leverage the multimodal capabilities of the AI agent to increase your development velocity with an example in which you upload a mockup with sketched-out reference UI features to add new functionalities to your app.

By the end of this course, you’ll understand agentic coding in-depth and learn to use it to make your development process faster, more efficient, and more enjoyable.

## Course Topics

This section provides a detailed, conceptual overview of each module covered in the course.

<details>
<summary><strong>1. AI Code Assistants 101</strong></summary>

This foundational module sets the stage for the entire course, transitioning the learner from traditional development paradigms to the new world of agentic AI. It begins with a comprehensive historical overview of AI in coding, meticulously tracing its evolution through distinct eras.

First, it explores the "Syntactic Era," characterized by tools like linters (e.g., ESLint) and basic autocompletion built into IDEs. These tools understood language *syntax* but had no semantic understanding of the developer's *intent*. They could find a missing semicolon but couldn't help design a function.

Second, the module discusses the "Statistical Era," where early machine learning models began offering more intelligent, context-aware suggestions. These tools, trained on large public code repositories, could suggest a method name or a common programming pattern, moving beyond simple token completion.

Third, it dives deep into the "Generative Era," the revolution sparked by Large Language Models (LLMs) like those powering GitHub Copilot and ChatGPT. This section explains *how* these tools work—using a "next-token prediction" model to generate entire blocks of code, functions, and even documentation from a natural language prompt. It highlights their incredible power for "scaffolding" (generating boilerplate) and "snippet generation" (writing a self-contained function). However, it also clearly defines their limitations: they are primarily "stateless," "one-shot" generators. They lack awareness of the broader file system, the project's dependencies, or the developer's iterative workflow. They generate code, but they don't *collaborate* in a stateful, multi-step process.

Finally, this module introduces the "Agentic Era," the central theme of the course, personified by tools like Windsurf. This section defines what makes a coding assistant an "agent." An agent, it explains, possesses three key attributes that generative LLMs lack:

1.  **Statefulness & Context:** The agent maintains an understanding of the entire project context, including the file structure, dependencies, and the developer's recent actions.
2.  **Planning & Decomposition:** When given a complex task (e.g., "add authentication"), an agent doesn't just generate one massive code block. It breaks the task down into a *plan* (e.g., "1. Create `AuthService.js`, 2. Modify `User.model.js`, 3. Add routes to `api.js`, 4. Create `LoginPage.jsx`").
3.  **Tool Use:** The agent can interact with the developer's environment. It can *read* files, *write* to files, *run terminal commands* (like `npm install` or `npm test`), and *observe the output* of those commands to inform its next step.

To solidify these concepts, the module concludes with a hands-on lab. Learners install Windsurf, integrate it into their IDE, and are guided through building their first application—a classic Snake game. This initial project is designed to provide an immediate "wow" moment, demonstrating how the agent can rapidly scaffold the HTML, CSS, and JavaScript, handle the game logic (like the game loop, keyboard inputs, and collision detection), and manage the project's file structure, achieving in minutes what might take a new developer hours to build from scratch. This practical application serves as a powerful, tangible introduction to the speed and collaborative power of agentic coding.

</details>

<details>
<summary><strong>2. Fixing Tests Automatically</strong></summary>

This module tackles one of the most common and time-consuming tasks in modern software development: debugging. It uses the specific, high-value use case of analyzing and fixing failing automated tests (e.g., in a Jest, Mocha, or PyTest environment) to demonstrate the agent's analytical and multi-file refactoring capabilities.

The module begins by framing the problem. In a complex application, a single code change can cause a cascade of test failures. A developer's traditional workflow involves manually reading the test runner's log, interpreting the stack trace, navigating to the file mentioned in the error, forming a hypothesis, making a change, and re-running the tests—a slow and often frustrating loop.

This is where the AI agent's "tool use" and "context awareness" shine. The module demonstrates a new workflow. The developer simply runs the test suite (e.g., `npm test`). When the tests fail, the developer can invoke the agent with a simple prompt like, "The tests are failing. Please analyze the logs and propose a fix."

The module then breaks down the agent's internal process, which is far more sophisticated than simple code generation:

1.  **Observation:** The agent first "reads" the terminal output from the test runner. It parses the error messages, identifies which specific tests failed (e.g., "`Auth.test.js`: 'should not allow login with incorrect password'"), and, most importantly, analyzes the stack trace to pinpoint the exact line of code where the error was thrown.
2.  **Hypothesis & Contextual Analysis:** The agent doesn't just look at the failing test file. It uses the stack trace and its understanding of the codebase to build a "context" of relevant files. It recognizes that the error thrown in `Auth.test.js` might originate in `AuthService.js`, or that a failed prop validation in `Profile.jsx` is due to a change in the data structure defined in `User.model.js`.
3.  **Multi-File Refactoring:** This is the core concept of the module. The agent demonstrates its ability to trace dependencies and propose changes *across multiple files*. The module presents a practical scenario, such as:
      * **The Task:** A developer renames a database field from `emailAddress` to `email`.
      * **The Failure:** Dozens of tests fail across the application.
      * **The Agent's Solution:** The agent identifies the root change. It then "greps" the entire codebase for all usages of `emailAddress` and systematically refactors them. This includes:
          * Updating the Mongoose/Prisma schema in `models/User.js`.
          * Updating the Joi/Zod validation in `validators/authValidator.js`.
          * Updating the API response in `controllers/userController.js`.
          * Updating the prop type in the `UserProfile.jsx` React component.
          * Finally, updating the failing `User.test.js` to use the new `email` field in its mock objects.

The module emphasizes the *collaborative* nature of this process. The agent presents its proposed changes (e.g., as a diff) to the developer, explaining *why* it is making each change. The developer can then review, accept, or even "course-correct" the agent ("No, for the frontend component, please use the prop `userEmail` instead"). This turns debugging from a solitary hunt into a high-speed, interactive partnership, drastically reducing the time spent on fixing regressions and refactoring code.

</details>

<details>
<summary><strong>3. How a Collaborative AI Code Agent Works</strong></summary>

This module is the theoretical core of the course, moving beyond *what* the agent can do to *how* it thinks. It equips learners with the essential mental models to understand the "mind" of the agent, transforming them from a casual user into a power user who can prompt, guide, and collaborate effectively. The module deconstructs the agentic architecture into its primary components.

First, it introduces the **Agentic Loop**, the fundamental "Observe-Think-Act" cycle that governs the agent's behavior. This is contrasted with the "Prompt-Generate" model of a simple LLM.

  * **Observe:** The agent ingests information from multiple sources: the user's prompt, the code in the active editor, the file tree, terminal output, and even the developer's *own actions* (see "Human-Action Tracking").
  * **Think:** This is the planning phase. The agent (using a powerful LLM as its "brain") analyzes the observed state and the user's goal. It decomposes the goal into a multi-step plan. For example, the prompt "Add a 'delete' button to each blog post" becomes a plan like: "1. Locate the `BlogPost.jsx` component. 2. Add a `<button>` element. 3. Create a `handleDelete` function. 4. This function needs to call an API, so I must check `apiRoutes.js` for a 'DELETE /api/posts/:id' endpoint. 5. This endpoint doesn't exist, so I must create it. 6. This endpoint needs to interact with the database, so I must...".
  * **Act:** The agent executes the *first* step of its plan. This "action" is not just generating code; it's using a *tool*. The tool could be `readFile('src/components/BlogPost.jsx')`, `runTerminalCommand('npm test')`, or `writeFile('src/api/apiRoutes.js', newCode)`.

Second, the module details the three pillars that make this loop possible:

1.  **Human-Action Tracking:** This is a key differentiator. The module explains that the agent is *always* watching. When the developer types, deletes, saves a file, or switches tabs, the agent registers this as new information. This allows for seamless collaboration. If the agent writes a function and the developer *manually* refactors the variable names, the agent *sees* this, updates its internal state, and uses the new variable names in its *next* step. The developer is not just giving prompts; their own coding actions *are* a form of prompting and feedback.
2.  **Tool Integration:** This section expands on the "Act" phase. The agent's "brain" (the LLM) is sandboxed; it cannot directly access the file system. It achieves this by being given a "toolbox" of available functions (APIs) it can call. The module explains that the LLM's output is not just code, but often a JSON object specifying a tool call, like: `{ "tool": "writeFile", "parameters": { "path": "src/App.js", "content": "..." } }`. This "tool-use" paradigm is what allows the agent to interact with the IDE, terminal, and file system, making it a true "agent" rather than just a "generator."
3.  **Context Awareness:** This is perhaps the most critical component. The module explains how the agent builds its "understanding" of the project. It's not limited to the (e.g.) 8K-128K token window of an LLM. It uses a sophisticated "context" engine, which combines:
      * **Static Context:** The entire file structure of the project.
      * **Dynamic Context:** The files the user currently has open or has recently edited.
      * **Task Context:** The user's prompt and the agent's internal plan.
      * **Retrieval-Augmented Context:** When the agent needs to know about a function in a file it hasn't read, it uses its "search" tool (covered in the next module) to find the relevant snippet and "augments" its short-term memory with it.

By the end of this module, the learner has a clear mental model of the agent as a stateful, tool-using planner. This understanding is crucial for the "course-correction" and advanced prompting techniques covered later, as the user learns to "think *with*" the agent, anticipating its plan and providing the exact context it needs.

</details>

<details>
<summary><strong>4. Search & Discovery for AI Agents</strong></summary>

This module is a deep dive into one of the most significant challenges for agentic systems: context retrieval. It directly addresses the "needle in a haystack" problem: in a codebase with millions of lines spread across thousands of files, how does the agent find the *exact* 100 lines of code relevant to the developer's immediate task? The LLM's context window is finite; stuffing the entire codebase into it is impossible. This module explains the "RAG" (Retrieval-Augmented Generation) pipeline that powers the agent's "Context Awareness."

The module starts by outlining the limitations of traditional search methods:

  * **Keyword Search (e.g., `grep`):** This is fast but "dumb." A search for "payment" will miss files that use the synonym "transaction" or "checkout." It's also noisy, returning results from documentation, test files, and logs, in addition to the actual implementation.
  * **Symbol-Based Search (IDE "Go to Definition"):** This is precise but requires the developer to *already know* the name of the function or variable. It's not helpful for discovery-based prompts like "Where is our payment logic?"

The module then introduces the **Multi-Step Retrieval Approach** that modern agents like Windsurf employ to overcome these challenges. This approach intelligently *finds and ranks* the most relevant information to construct a "perfect", concise context to feed to the LLM.

1.  **Step 1: Semantic Search (Vector-based Retrieval):** This is the first and most powerful step. The module explains that when the project is opened, the agent "indexes" the codebase. It uses an embedding model to convert code blocks, functions, and files into *vectors*—numerical representations of their semantic meaning. When the user asks, "Fix the payment bug," the agent embeds this *query* and performs a vector search. This search finds code snippets that are *semantically similar* to "fix payment bug," even if they use different words. It will instantly find `processTransaction()`, `StripeService.js`, and `Checkout.jsx` because their *meaning* is related. This initial step casts a wide, intelligent net, gathering all *candidate* files.
2.  **Step 2: Graph-Based Analysis (Dependency Tracing):** The agent doesn't just treat these files as a random list. It analyzes their relationships. It constructs a mini-dependency graph, noting that `Checkout.jsx` *imports* `StripeService.js`, which in turn *uses* a configuration from `env.config.js`. This graph-awareness allows the agent to understand *how* the relevant pieces of code are connected, which is crucial for multi-file refactoring.
3.  **Step 3: Intelligent Filtering and Re-ranking:** The agent now has a list of candidate files and their relationships. It needs to decide which ones are *most* important to include in the limited context window. It uses a "re-ranker" that considers multiple heuristics, such as:
      * **Relevance:** How semantically close is this file to the original prompt?
      * **Recency:** Has the developer edited this file in the last 5 minutes? (This leverages the "Human-Action Tracking" from the previous module).
      * **Active File:** Is this the file the developer is *currently* looking at? This is given very high priority.
      * **Graph Proximity:** Is this file directly imported by another high-priority file?
4.  **Step 4: Context "Stuffing":** The agent takes the top-ranked files and code snippets, serializes them into text, and "stuffs" them into the system prompt that is sent to the LLM. The final prompt to the LLM looks something like: "User: 'Fix the payment bug'. Context: [Contents of `StripeService.js`...] [Contents of `Checkout.jsx`...] [Relevant function from `apiRoutes.js`...]. Now, please generate a plan."

This module explains *why* the agent's ability to "find" the right code feels magical. It's a sophisticated pipeline of embedding, searching, and ranking. Understanding this process allows developers to write better prompts, knowing that the agent is excelling at semantic, not just keyword-based, understanding.

</details>

<details>
<summary><strong>5. Understanding Large Codebases</strong></summary>

This module provides one of the highest-value use cases for an AI coding agent: accelerating developer onboarding and modernizing legacy code. It tackles the immense cognitive load of joining a new team or a new project and being faced with a large, old, and often poorly documented codebase. The module demonstrates how the agent can act as an instant "subject matter expert" and a "tireless refactoring partner."

The module begins by establishing the "legacy code" scenario: a developer is tasked with maintaining a project that is several years old. It might be written in an older framework (e.g., AngularJS, or an old version of React with class components), use deprecated packages, and have little to no useful documentation. The original developers are long gone. The "time to first contribution" in such a project can be weeks.

The first part of the module focuses on **Analysis and Understanding**. The developer uses Windsurf to "interview" the codebase. This section shows how to use high-level, exploratory prompts to build a mental model of the project:

  * **Architecture:** "Explain the high-level folder structure of this project. What is the purpose of the `common/`, `services/`, and `views/` directories?"
  * **Data Flow Tracing:** "Trace the data flow for a new user registration. Start from the UI, through the API, to the database. List all the key files and functions involved."
  * **Dependency Analysis:** "Read the `package.json`. Identify all major dependencies. Are any of them deprecated or have known security vulnerabilities? What are the latest versions?"
  * **Code Explanation:** The developer can simply highlight a large, confusing function in a file like `utils.js` and ask the agent, "Explain what this function does, what its parameters are, and what it returns."

The second part of the module moves from analysis to **Action: Modernization and Upgrading**. This is where the agent's multi-file refactoring and planning capabilities are put to the test. The module walks through a concrete, challenging task:

  * **The Task:** "We need to upgrade this project from React 16.5 (using class components) to React 18 (using functional components and Hooks). We also need to update `react-router-dom` from v5 to v6."
  * **The Agent's Plan:** The agent is given this high-level task. It responds not with a wall of code, but with a *plan*:
    1.  "This is a significant migration. I will start by consulting the official migration guides for React and React Router to identify all breaking changes."
    2.  "I will scan the codebase for deprecated patterns (e.g., `componentWillMount`, `useHistory`, `<Switch>`)."
    3.  "I will go file by file, starting with the `components/` directory, and refactor each class component to a functional component using `useState`, `useEffect`, etc."
    4.  "I will replace all instances of `useHistory` with `useNavigate` and `Switch` with `Routes` as per the `react-router-dom` v6 guide."
    5.  "After refactoring each component, I will attempt to run the test suite to ensure I have not broken functionality."
  * **The Collaborative Workflow:** The module emphasizes that this is a *partnership*. The agent refactors `Navbar.jsx`. The developer reviews the diff, provides feedback ("Good, but you missed converting this `shouldComponentUpdate` logic to a `React.memo`"), and the agent makes the refinement. This iterative loop—*Agent refactors -\> Agent tests -\> Developer reviews -\> Agent refines*—allows for the safe, systematic, and incredibly fast modernization of a large application. The agent handles the 90% of "grunt work" (syntactic changes), freeing the developer to focus on the 10% of high-level architectural decisions and logical reviews.

</details>

<details>
<summary><strong>6. Wikipedia Analysis App – Data Analysis</strong></summary>

This is the first module in a multi-part project where learners build a complete application from scratch using Windsurf. This initial module focuses purely on the backend data processing and analysis logic, creating a functional command-line tool. It demonstrates how to use the agent to scaffold a new project, write core logic, and chain multiple functions together to create an end-to-end data pipeline.

The module begins with an empty directory. The developer's first prompt is one of **Project Scaffolding**: "Initialize a new Node.js project. We will be building a Wikipedia word frequency analyzer. Please set up a `package.json` and install `axios` for fetching data and `cheerio` for parsing HTML." The agent executes these terminal commands and creates the initial file structure.

Next, the module breaks down the development of the app into a series of logical, "task-based" prompts, building one function at a time.

1.  **Task 1: Data Retrieval (The "E" in ETL - Extract):**

      * **Prompt:** "Create a new file `wikipediaService.js`. Inside, write an asynchronous function `fetchArticle(title)` that uses `axios` to fetch the raw HTML content of a Wikipedia page. The URL should be `https://en.wikipedia.org/wiki/TITLE`. It should handle potential 404 errors or other network issues gracefully by logging the error and returning `null`."
      * **Agent's Action:** The agent creates the file, imports `axios`, writes the `async/await` function inside a `try/catch` block, and exports it.

2.  **Task 2: Data Parsing (The "T" in ETL - Transform, Part 1):**

      * **Prompt:** "Now, create a function `parseArticleContent(html)`. This function should take the raw HTML string from the previous step. Using `cheerio`, load the HTML and extract *only* the text from the main article body. We want to ignore the sidebar, header, footer, and citation links. The main content is usually within the `div#bodyContent`."
      * **Agent's Action:** The agent imports `cheerio`, writes the function, and uses Cheerio's jQuery-like selectors (`$('#bodyContent').text()`) to grab the article text. It also demonstrates refinement by showing how to `find()` and `remove()` elements like citation brackets (`sup.reference`) *before* extracting the text, ensuring a cleaner output.

3.  **Task 3: Data Analysis (The "T" in ETL - Transform, Part 2):**

      * **Prompt:** "Finally, create a function `analyzeWordFrequency(text)`. This function should take the plain text string from the previous step and perform a word frequency analysis. It needs to:
        1.  Convert the entire text to lowercase.
        2.  Remove all punctuation (like periods, commas, etc.).
        3.  Split the text into an array of individual words.
        4.  Filter out a list of common "stop words" (like 'the', 'is', 'a', 'in', 'an'). Please generate a comprehensive list of about 50 common English stop words.
        5.  Count the occurrences of each remaining word.
        6.  Return an array of objects (e.g., `[{word: 'science', count: 97}, ...]`), sorted in descending order by count, limited to the top 20 words."
      * **Agent's Action:** The agent writes this function, including the stop word list, using regular expressions for cleaning, and a `Map` or plain object for counting, before sorting and slicing the result.

4.  **Task 4: Putting It All Together:**

      * **Prompt:** "Create a `main.js` file. This file should import the three functions we just built. It should take a command-line argument for the article title. It should then call the functions in sequence: `fetchArticle`, then `parseArticleContent`, then `analyzeWordFrequency`. Finally, it should `console.log` the top 20 words in a readable format."
      * **Agent's Action:** The agent creates the `main.js` file, uses `process.argv` to get the command-line arguments, and chains the functions together using `await`, completing the command-line application.

This module provides a powerful lesson in "scaffolding-based development." The developer acts as an architect, defining *what* needs to be done, while the agent acts as the developer, handling the *implementation* details, allowing for the rapid creation of a functional data analysis tool.

</details>

<details>
<summary><strong>7. Wikipedia Analysis App – Caching</strong></summary>

This module is a critical lesson in optimization, refactoring, and, most importantly, the art of "course-correction" when collaborating with an AI agent. It takes the functional app from the previous module and addresses a major flaw: performance. The app is slow and inefficient because it hits the live Wikipedia API on every single request, even for the same term.

The module begins with **Identifying the Bottleneck**. The developer states the problem: "Our app is slow. We are making a new `axios` request every time we run the app for 'React'. This is bad for performance and might get us rate-limited by Wikipedia. We need to add caching."

The first task is **Implementing a Caching Layer**.

  * **Prompt:** "Let's refactor `wikipediaService.js`. We need to add a simple in-memory cache to our `fetchArticle` function. Before making an `axios` request, check if the article title is already in our cache. If it is, return the cached HTML immediately. If not, make the network request, store the result in the cache, and then return it."
  * **Agent's Action:** The agent implements this logic, creating a simple `const cache = {};` at the top of the file and adding the `if (cache[title]) { ... }` logic to the function.

Now, the module introduces its core learning objective: **Course-Correction for Unexpected Results**. This is where the developer's role as a *senior reviewer* becomes paramount. The module explores two common scenarios where the agent's "naïve" first pass is functional but flawed.

**Scenario 1: The "Memory Leak" Problem**

  * **The Problem:** The developer reviews the agent's code and identifies a long-term issue. "This cache is a good start, but it's unbounded. It will grow forever for every new article we search, which is a memory leak. We need to add a cache eviction policy."
  * **The Corrective Prompt:** The developer provides a more specific, refined prompt: "This is a problem. Please refactor the cache. Don't just use a plain object. Either implement a simple TTL (Time To Live) so that entries expire after 1 hour, or use an LRU (Least Recently Used) policy to keep the cache size limited to, say, 100 entries. Using a library like `node-cache` is acceptable."
  * **Agent's Refined Solution:** The agent, now with this new constraint, apologizes for the oversight and refactors its own code. It might `npm install node-cache`, import it, and instantiate it (e.g., `const myCache = new NodeCache({ stdTTL: 3600 });`), replacing the simple object with a more robust, production-ready solution.

**Scenario 2: The "Buggy Logic" Problem**

  * **The Problem:** The developer tests the new caching feature and finds a bug. A user misspells an article title (e.g., "Reaact"). The `fetchArticle` function (from Module 6) correctly handles the 404 and returns `null`. The agent's new caching logic, however, *caches this `null` value*. Now, even if the user corrects their typo to "React," the app keeps returning the cached `null` (or if they search "Reaact" again, it returns the cached failure instead of re-trying).
  * **The Corrective Prompt:** The developer spots this bug and gives a precise corrective prompt: "I found a bug. Your caching logic is caching `null` results from 404 errors. This is incorrect. We should *only* cache successful, non-null responses. Please modify the logic so that if `fetchArticle` returns `null` or an error, the result is *not* stored in the cache."
  * **Agent's Refined Solution:** The agent again acknowledges the feedback and modifies its code, moving the `cache.set(...)` call to be *inside* the `try` block *after* a successful `axios` response, and ensuring the `catch` block *does not* cache the error.

This module is arguably the most important in the course for practical, real-world development. It teaches learners that an AI agent is a "junior developer with superpowers." It's incredibly fast but needs the guidance and domain expertise of a "senior developer" (the user) to review its work, spot logical flaws, and provide corrective feedback.

</details>

<details>
<summary><strong>8. Wikipedia Analysis App – Fullstack App</strong></summary>

In this module, the project evolves from a command-line tool into a full-stack, interactive web application. This provides the scaffolding for demonstrating Windsurf's "power user" features, showing how its deep integration into the IDE maximizes developer velocity. The developer learns to use specific commands, `@mentions`, and contextual autocomplete to build the frontend and API with remarkable speed.

The module starts with the high-level task of **Going Full-Stack**.

  * **Prompt:** "Let's turn our Wikipedia analyzer into a web app. Please set up a simple Express.js server to expose our analysis logic as an API. Then, create a basic `index.html`, `style.css`, and `client.js` frontend to consume it. Install `express` and `cors`."
  * **Agent's Action:** The agent installs the new dependencies and scaffolds the new files.

The build-out is then broken into two parallel tasks, demonstrating how the agent can work across the full stack.

1.  **Backend: Creating the API:**

      * **Prompt:** "In a new `server.js` file, create an Express server. It should have one endpoint: `GET /api/analyze`. This endpoint should take a URL query parameter named `term`. Inside the route handler, you should call the `fetchArticle`, `parseArticleContent`, and `analyzeWordFrequency` functions we already built in `wikipediaService.js`. The final word frequency array should be sent back as a JSON response. Don't forget to use the `cors` middleware."
      * **Agent's Action:** The agent writes the complete `server.js` file, correctly importing the service functions, setting up the route, and handling the query parameter.

2.  **Frontend: Building the UI:**

      * **Prompt:** "In `index.html`, create a simple UI with a heading, a text input with an ID `search-input`, a button with an ID `search-button`, and a `div` with an ID `results-container`. In `client.js`, add an event listener to the button. On click, it should get the value from the input, construct the API URL (e.g., `http://localhost:3000/api/analyze?term=...`), and use the `fetch` API to call our backend. When the JSON data is returned, it should render the results (word and count) as a list inside the `results-container`."
      * **Agent's Action:** The agent writes the HTML and the JavaScript event listener logic, completing the "round trip" for the data.

With the app now functional, the module shifts focus to **Windsurf "Tips and Tricks"**. It demonstrates how to use the agent's special features *during* the development process to work even faster.

  * **`@mentions` for Contextual Prompting:** The developer finds a bug: the API call is failing. Instead of a vague prompt, the developer uses `@mentions` to direct the agent's attention.
      * **Prompt:** "The `fetch` in `@client.js` is failing with a 404. Can you check the route definition in `@server.js`? I think there's a mismatch."
      * **Benefit:** The agent instantly knows which two files to compare, identifies the typo (e.g., `/api/analyze` vs `/api/analysis`), and proposes the fix.
  * **Contextual Autocomplete:** The developer decides to add a "Clear" button. They type `const clearBtn = ...`. Windsurf's autocomplete doesn't just suggest `document.getElementById('clear-button')`; it suggests the *entire block of code*: `const clearBtn = document.getElementById('clear-button'); clearBtn.addEventListener('click', () => { document.getElementById('results-container').innerHTML = ''; document.getElementById('search-input').value = ''; });` It anticipates the *intent* of a "Clear" button and writes the handler for it.
  * **The `explain` Functionality:** The developer is new to Chart.js and wants to add visualization.
      * **Prompt:** "Let's use Chart.js to make a bar chart of the results instead of a list. Please refactor `@client.js` to use it."
      * **Agent's Action:** The agent adds the Chart.js CDN link to `index.html` and rewrites the `fetch` callback in `client.js` to destroy the old chart (if it exists) and create a `new Chart(...)`, correctly mapping the words to `labels` and counts to `data`.
      * **The Follow-up:** The developer highlights the new `new Chart(...)` block and invokes the agent's **`explain`** command. The agent provides a detailed, natural-language breakdown: "This code creates a new bar chart. The `labels` key is being populated by mapping over your API results to get the 'word' from each object. The `data` key is being populated from the 'count' property. This `options` block...". This turns the agent into an on-demand, personal tutor.

This module teaches the developer to move from giving "tasks" to having a "conversation" with their IDE, using a rich vocabulary of mentions, commands, and autocompletions to build and understand code.

</details>

<details>
<summary><strong>9. Wikipedia Analysis App – Polish</strong></summary>

This final project module is the capstone, showcasing the most futuristic and powerful capabilities of an agentic system: **multimodality**. It focuses on "polishing" the application's UI/UX, but it does so by moving beyond text-based prompts. The developer learns to use *visuals* (sketches, mockups) as a primary form of communication with the agent.

The module begins with the functional-but-basic web app from Module 8. The developer wants to improve the user experience but finds it difficult to describe UI changes purely in text.

The new workflow starts with **Multimodal Input**.

1.  **The Sketch:** The developer takes a screenshot of the current web app and opens it in a simple drawing tool (like Excalidraw, or even MS Paint).
2.  **The Annotation:** On this sketch, the developer draws two new UI elements:
      * A "Loading..." spinner (e.g., a simple circle with an arrow) right next to the "Search" button.
      * A new box on the right-hand side of the page, titled "Search History," with a list of placeholder "React," "Node.js," "AI," etc.
3.  **The Prompt (Image + Text):** The developer uploads this *annotated image* to Windsurf and provides a simple, coordinating text prompt: "[Image attached] Let's polish the UI. I want to add the two new features I've sketched in this mockup."

The module then details the agent's "thinking" process as it **Interprets the Visual Data**.

  * The agent's "vision model" analyzes the image. It diffs the image from a "clean" understanding of the current app.
  * It identifies the new "Loading..." text/drawing and correlates it with the "Search" button. It understands this is a *state-based* element.
  * It identifies the new "Search History" box and understands its *content* (a list of past search terms).

The agent then formulates a **Multi-Step Execution Plan** based on both the text *and* the visual prompt:

1.  "Understood. Based on your mockup, I will add a 'loading' indicator and a 'search history' panel.
2.  **For the Spinner:** I will modify `index.html` to add a 'spinner' element (e.g., a `div` with a 'spinner' class) and set its default `display` to `none` in `style.css`. Then, I will update `client.js` to:
      * Set the spinner's display to `block` *before* the `fetch` call is made.
      * Set the spinner's display back to `none` in the `.finally()` block of the `fetch` promise, ensuring it hides whether the call succeeds or fails.
3.  **For the History Panel:** I will modify `index.html` to add a new `<div id="history-panel">`...`</div>`. Then, I will update `client.js` to:
      * Initialize an empty `history = []` array.
      * Inside the search button's click handler, I will `unshift` the new `searchTerm` into this array.
      * I'll add logic to remove duplicates and keep the array limited to the 5 most recent items.
      * I will create a new function `renderHistory()` that clears the history panel and re-populates it with the items from the `history` array.
      * I will call `renderHistory()` after each successful search."

The agent then executes this plan, making edits across `index.html`, `style.css`, and `client.js` from a single, multimodal prompt.

The module concludes with a final "polish" prompt, demonstrating the agent's ability to "chain" these new features together.

  * **Final Prompt:** "This is perfect. One last thing: make the items in the 'Search History' list clickable. When a user clicks a history item, it should re-run the search for that term."
  * **Agent's Action:** The agent modifies the `renderHistory()` function. It no longer creates simple list items, but creates `<button>` or `<a>` elements, adding an event listener to each one that calls the main search function with the corresponding term.

This final module solidifies the course's core thesis: the future of development is not just "writing" code, but "collaborating" with an agent using a rich, multi-modal language of text, code, and visuals to build, refine, and polish applications at an unprecedented velocity.

</details>

## Acknowledgement and Disclaimer

This repository is intended solely for educational and learning purposes, providing a personal space to store notes, projects, and exercises from the "Build Apps with Windsurf’s AI Coding Agents" course.

All course materials, content, and intellectual property are the exclusive property of **[DeepLearning.AI](https://www.deeplearning.ai/)** and its partners, including **[WindSurf](https://windsurf.com/)**. This repository is not affiliated with, endorsed by, or in any way officially connected with DeepLearning.AI or WindSurf.

All rights, titles, and interests in and to the original course content are reserved by DeepLearning.AI.

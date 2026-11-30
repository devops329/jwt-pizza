# Curiosity Report: Automated AI Code Review for Pull Requests

In my internship at a company called GoEngineer, the DevOps team I worked with had their pipelines set up so that an AI agent would automatically review pull requests and point out vulnerabilities or potential mistake. It would leave these comments directly in the Pull Request to keep everything in one place. This was a great tool to assist the team, not replacing manual code reviews, but it helped to catch some things early and get fast feedback. I wanted to dive into the process for setting this up with GitHub Actions. I will also discuss the benefits, drawbacks, and some different methods for this.

## Research

This process is fairly straightforward. It's best utilized when you're working with a team of developers and needing to review pull requests made by other team members. It can help catch some mistakes that a human may miss due to review fatigue, knowledge gaps, or simply from rushing through the review process too quickly. In the end, it shouldn't replace human code reviews, but it can make the process a little bit easier for the reviewer.

The main drawbacks of this process include leaking trade secrets or other privacy concerns involved with sending your comapny code to an AI agent. Additionally, any AI usage comes with some cost. The cost for this process will scale along with the size and quantity of Pull Requests.

The simplest way to apply this is to add a GitHub Actions workflow that triggers on Pull Request. You just need to add an AI API key like from ChatGPT. We will set up a GitHub Actions workflow that queries ChatGPT, delivers a set prompt, and automatically adds comments into the Pull Request based on the response.

## Setup Experiment

[source](https://dev.to/paul_robertson_e844997d2b/ai-powered-code-review-automate-pull-request-analysis-with-github-actions-j90)

First, create a new github actions workflow YAML file, `.github/workflows/ai-code-review.yml`

```YAML
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Get changed files
        id: changed-files
        uses: tj-actions/changed-files@v40
        with:
          files: |
            **/*.js
            **/*.ts
            **/*.py
            **/*.java
            **/*.go
            **/*.rb

      - name: AI Code Review
        if: steps.changed-files.outputs.any_changed == 'true'
        uses: ./.github/actions/ai-review
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          changed-files: ${{ steps.changed-files.outputs.all_changed_files }}
```

This YAML file triggers on pull request, fetches the modified files, and triggers another a GitHub Action file we will create, using the api key, github token, and changed files as inputs.

Next, we create the GitHub Action script, `.github/actions/ai-review/action.yml`

```YAML
name: 'AI Code Review'
description: 'Analyze code changes using AI'
inputs:
  openai-api-key:
    description: 'OpenAI API Key'
    required: true
  github-token:
    description: 'GitHub Token'
    required: true
  changed-files:
    description: 'List of changed files'
    required: true

runs:
  using: 'node20'
  main: 'index.js'
```

This file simply runs the `.github/actions/ai-review/index.js` file we will create next with the provided inputs.

```js
const core = require('@actions/core');
const github = require('@actions/github');
const OpenAI = require('openai');
const fs = require('fs');

async function run() {
  try {
    const openaiApiKey = core.getInput('openai-api-key');
    const githubToken = core.getInput('github-token');
    const changedFiles = core.getInput('changed-files').split(' ');

    const openai = new OpenAI({ apiKey: openaiApiKey });
    const octokit = github.getOctokit(githubToken);

    const context = github.context;
    const { owner, repo } = context.repo;
    const pullNumber = context.payload.pull_request.number;

    // Process each changed file
    for (const file of changedFiles) {
      if (file.trim()) {
        await reviewFile(openai, octokit, owner, repo, pullNumber, file.trim());
      }
    }
  } catch (error) {
    core.setFailed(error.message);
  }
}

async function reviewFile(openai, octokit, owner, repo, pullNumber, filePath) {
  try {
    // Read file content
    const fileContent = fs.readFileSync(filePath, 'utf8');

    // Get file extension for language-specific prompts
    const fileExtension = filePath.split('.').pop();

    // Generate AI review
    const review = await generateReview(openai, fileContent, filePath, fileExtension);

    if (review.issues.length > 0) {
      // Post review comments
      await postReviewComments(octokit, owner, repo, pullNumber, filePath, review);
    }
  } catch (error) {
    console.error(`Error reviewing file ${filePath}:`, error);
  }
}

run();
```

This piece of the script sets up the connections to OpenAI and to the GitHub Pull Request.
Next, add on the `getLanguagePrompt` and `generateReview` functions to generate an appropriate prompt and send everything to ChatGPT.

```js
function getLanguagePrompt(fileExtension) {
  const prompts = {
    'js': `
      Analyze this JavaScript code for:
      - Potential security vulnerabilities (XSS, injection attacks)
      - Performance issues (unnecessary loops, memory leaks)
      - ES6+ best practices
      - Error handling
      - Code clarity and maintainability
    `,
    'py': `
      Analyze this Python code for:
      - PEP 8 compliance
      - Security issues (SQL injection, unsafe eval)
      - Performance bottlenecks
      - Proper exception handling
      - Type hints usage
    `,
    'ts': `
      Analyze this TypeScript code for:
      - Type safety issues
      - Proper interface usage
      - Generic type constraints
      - Async/await best practices
      - Import/export organization
    `,
    'java': `
      Analyze this Java code for:
      - Memory management issues
      - Thread safety concerns
      - Exception handling patterns
      - SOLID principles adherence
      - Resource cleanup (try-with-resources)
    `
  };

  return prompts[fileExtension] || prompts['js'];
}

async function generateReview(openai, fileContent, filePath, fileExtension) {
  const prompt = `
    ${getLanguagePrompt(fileExtension)}

    File: ${filePath}

    Code:
    \`\`\`
    ${fileContent}
    \`\`\`

    Provide feedback in JSON format:
    {
      "issues": [
        {
          "line": number,
          "severity": "high|medium|low",
          "type": "security|performance|style|logic",
          "message": "Clear description of the issue",
          "suggestion": "Specific code improvement suggestion"
        }
      ],
      "summary": "Overall assessment of the code quality"
    }

    Only report actual issues. If the code is good, return empty issues array.
  `;

  const response = await openai.chat.completions.create({
    model: 'gpt-4o-mini', // Cost-effective model
    messages: [{ role: 'user', content: prompt }],
    temperature: 0.1,
    max_tokens: 1000
  });

  try {
    return JSON.parse(response.choices[0].message.content);
  } catch (error) {
    console.error('Failed to parse AI response:', error);
    return { issues: [], summary: 'Failed to analyze code' };
  }
}
```

This will request for the AI to send back a response in a parseable JSON format we can use for the next step. 
Finally, we add the `postReviewComments` function to put the AI comments directly into your pull request.

```js
async function postReviewComments(octokit, owner, repo, pullNumber, filePath, review) {
  // Get PR diff to find line numbers
  const { data: pullRequest } = await octokit.rest.pulls.get({
    owner,
    repo,
    pull_number: pullNumber
  });

  // Post individual line comments for specific issues
  for (const issue of review.issues) {
    if (issue.line && issue.severity !== 'low') {
      await octokit.rest.pulls.createReviewComment({
        owner,
        repo,
        pull_number: pullNumber,
        commit_id: pullRequest.head.sha,
        path: filePath,
        line: issue.line,
        body: formatComment(issue)
      });
    }
  }

  // Post summary comment if there are multiple issues
  if (review.issues.length > 3) {
    await octokit.rest.issues.createComment({
      owner,
      repo,
      issue_number: pullNumber,
      body: formatSummaryComment(filePath, review)
    });
  }
}

function formatComment(issue) {
  const emoji = {
    'high': '🚨',
    'medium': '⚠️',
    'low': '💡'
  };

  return `
${emoji[issue.severity]} **${issue.type.toUpperCase()}**: ${issue.message}

**Suggestion:**
\`\`\`
${issue.suggestion}
\`\`\`

*Generated by AI Code Review*
  `;
}

function formatSummaryComment(filePath, review) {
  const highIssues = review.issues.filter(i => i.severity === 'high').length;
  const mediumIssues = review.issues.filter(i => i.severity === 'medium').length;

  return `
## 🤖 AI Code Review Summary for \`${filePath}\`

${review.summary}

**Issues Found:**
- 🚨 High Priority: ${highIssues}
- ⚠️ Medium Priority: ${mediumIssues}

*This is an automated review. Please verify suggestions before implementing.*
  `;
}
```

With this all put together, we should now have an automated API call to ChatGPT whenever we post a Pull Request that will give us feedback on our code automatically.
The only thing left we need to do is add the secrets to github and create a pull request to test it out.
The `GITHUB_TOKEN` is automatically available, so you just need to add an `OPENAI_API_KEY`.
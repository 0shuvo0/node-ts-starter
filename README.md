# Node.js + TypeScript Starter

A minimal starter template for building Node.js applications with TypeScript.

## Quick Start

Create a new project from this template:

```bash
npx degit 0shuvo0/node-ts-starter my-app
cd my-app
npm install
```

Start the development server:

```bash
npm run dev
```

Build the project:

```bash
npm run build
```

Run the compiled application:

```bash
npm start
```

### Bonus: Create a Shell Alias

If you use this template frequently, you can create a shell alias to bootstrap a new project with a single command.

Open your shell configuration file (e.g. `~/.bashrc`, `~/.zshrc`, or `~/.config/fish/config.fish`) and add:

```bash
alias nodets="npx degit 0shuvo0/node-ts-starter . && npm install && npm run dev"
```

Then reload your shell:

```bash
source ~/.zshrc
# or
source ~/.bashrc
```

Now, create a new directory, `cd` into it, and run:

```bash
nodets
```

This will clone the template into the current directory, install the dependencies, and start the development server.

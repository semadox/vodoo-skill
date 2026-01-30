# vodoo-skill

A [Claude Code](https://claude.ai/code) skill for interacting with Odoo ERP via the [vodoo](https://github.com/semadox/vodoo) CLI.

## What is this?

This skill teaches Claude Code how to use the vodoo CLI tool to query and manage Odoo data including:

- Helpdesk tickets
- Project tasks
- Projects
- CRM leads/opportunities
- Knowledge articles
- Any Odoo model via generic CRUD

## Installation

### Option 1: User-global (recommended)

Copy the `vodoo` folder to your Claude skills directory:

```bash
# Clone this repo
git clone https://github.com/semadox/vodoo-skill.git

# Copy to Claude skills directory
cp -r vodoo-skill/vodoo ~/.claude/skills/
```

### Option 2: Project-local

Copy to your project's `.claude/skills/` directory:

```bash
cp -r vodoo-skill/vodoo /path/to/your/project/.claude/skills/
```

## Prerequisites

1. **uv** - The Python package manager ([install](https://docs.astral.sh/uv/getting-started/installation/))

2. **Odoo credentials** - Create config file (recommended):

   ```bash
   mkdir -p ~/.config/vodoo
   cat > ~/.config/vodoo/config.env << 'EOF'
   ODOO_URL=https://your-odoo.com
   ODOO_DATABASE=your-database
   ODOO_USERNAME=your-username
   ODOO_PASSWORD=your-api-key
   EOF
   chmod 600 ~/.config/vodoo/config.env
   ```

   Config is loaded from (first found):
   - `~/.config/vodoo/config.env` (recommended)
   - `.vodoo.env`
   - `.env`

## Usage

Once installed, Claude Code will automatically use this skill when you ask about Odoo data. Examples:

- "Show me open helpdesk tickets"
- "Create a task in the Website project"
- "Add a note to CRM lead 123"
- "What are the stages for project tasks?"
- "List all partners with email containing @acme.com"

## About vodoo

[vodoo](https://github.com/semadox/vodoo) is a Python CLI tool for interacting with Odoo via XML-RPC. It can be run without installation using `uvx vodoo`.

## License

MIT License - see [LICENSE](LICENSE)

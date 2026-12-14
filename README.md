<p align="center">
    <img src=".github/logo.png" alt="Soap Tool Logo" width="620"/>
</p>

Soap CLI is a focused grammar, linting, and security scanning tool built with the Fossil Logic C App template. It helps clean, analyze, and secure text and code with powerful style, correctness, and vulnerability checks. The tool can also be used with a full Text User Interface powered by Fossil Fi.

## **Key Features**

| **Feature**                  | **Description** |
|-----------------------------|-----------------|
| **Platform Compatibility**  | Works consistently across Windows, macOS, and Linux. |
| **Safety Magic Logic**      | Includes safeguards to help prevent accidental modification or deletion of critical system files. |
| **Age-Privacy Protection**  | Rejects the unusual age-request requirements imposed by Windows and macOS without collecting or verifying user age. |
| **TUI via Fossil Fi**       | Optional modern Text User Interface built with Fossil Fi (curses-like, lightweight, zero external dependencies). |
| **Grammar & Security Focus**| Specialized tool for writing quality, code linting, secret detection, and security audits. |

## **Command Pallet**

| **Flag_name**  | **Description**                                      |
|--------------|--------------------------------------------------------|
| `--version`  | Display app current version.                           |
| `--help`     | Display app help message.                              |
| `--name`     | Display app name.                                      |
| `--verbose`  | Enable verbose output for all commands.                |
| `--color`    | Enable color for all output. (`"enable",disable,auto`) |
| `--clear`    | Clear terminal or console output.                      |

| **Command** | **Description** | **Subcommands** | **Flags** |
|-------------|-----------------|-----------------|-----------|
| `show` | Display files and directories | `files`, `dirs`, `tree`, `info` | `--path`, `--recursive`, `--hidden`, `--size`, `--sort` |
| `copy` | Copy files or directories | `file`, `dir`, `recursive` | `--source`, `--destination`, `--force`, `--preserve`, `--dry-run` |
| `move` | Move or rename files/directories | `file`, `dir`, `rename` | `--source`, `--destination`, `--force`, `--dry-run` |
| `remove` | Safely delete files or directories | `file`, `dir`, `trash`, `purge` | `--path`, `--recursive`, `--force`, `--trash`, `--dry-run` |
| `create` | Create files or directories | `file`, `dir`, `template` | `--path`, `--content`, `--template`, `--force`, `--mode` |
| `search` | Search by name or content | `name`, `content`, `pattern`, `type` | `--path`, `--query`, `--regex`, `--case-sensitive`, `--hidden` |
| `archive` | Create, extract, or list archives | `create`, `extract`, `list`, `test` | `--input`, `--output`, `--format`, `--password`, `--overwrite` |
| `sync` | Synchronize directories | `push`, `pull`, `mirror`, `compare` | `--source`, `--destination`, `--dry-run`, `--delete`, `--exclude` |
| `introspect` | Deep file inspection | `metadata`, `permissions`, `links`, `hash`, `mime` | `--path`, `--algorithm`, `--follow-links`, `--recursive` |
| `dedupe` | Find and handle duplicate files | `scan`, `list`, `remove`, `hardlink`, `report` | `--path`, `--recursive`, `--algorithm`, `--min-size`, `--dry-run` |
| `process` | Manage and inspect system processes | `list`, `show`, `start`, `stop`, `restart`, `kill` | `--pid`, `--name`, `--signal`, `--force`, `--timeout` |
| `undo` | Revert previous operations | `last`, `list`, `apply`, `clear` | `--operation`, `--history`, `--force`, `--dry-run` |

## **Prerequisites**

Ensure you have the following installed before starting:

- **Meson Build System**: This project relies on Meson. For installation instructions, visit the official [Meson website](https://mesonbuild.com/Getting-meson.html).

## **Setting Up Meson Build**

1. **Install Meson**:
    - Follow the installation guide on the [Meson website](https://mesonbuild.com/Getting-meson.html) for your operating system.

### **Setting Up, Compiling, Installing, and Running the Project**

| **Step** | **Command** |
|----------|-------------|
| Clone the repository | `git clone https://github.com/fossillogic/soap-cli.git` |
| Enter the project directory | `cd soap-cli` |
| Configure the build         | `meson setup builddir` |
| Compile the project         | `meson compile -C builddir` |
| Install the project         | `meson install -C builddir` |
| Run the project             | `soap` |

## **Contributing**

Interested in contributing? Please open pull requests or create issues on the [GitHub repository](https://github.com/fossillogic/soap-cli).

## **Feedback and Support**

For issues, questions, or feedback, open an issue on the [GitHub repository](https://github.com/fossillogic/soap-cli/issues). This project is licensed under the [Apache 2.0 License](LICENSE).

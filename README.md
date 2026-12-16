<p align="center">
    <img src=".github/logo.png" alt="Soap Tool Logo" width="620"/>
</p>

Soap CLI is a focused grammar, linting, and security scanning tool built with the Fossil Logic. It helps clean, analyze, and secure text and code with powerful style, correctness, and vulnerability checks. The tool can also be used with a full Text User Interface powered by Fossil Fi.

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

| **Command** | **Description** | **Short_Key_Flags** | **Long_Key_Flags** |
|-------------|-----------------|-----------------|-----------|
| `...` | N/A | N/A | N/A |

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

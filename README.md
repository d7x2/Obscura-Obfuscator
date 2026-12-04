# Obscura-Obfuscator

Obscura.py

Python Code Protection & Obfuscation Tool

Documentation Version: 1.0
Last Updated: December 5, 2026
Default Protection Level: Ultra
Default Payload Mode: Universal

Overview

Obscura.py is an offline Python code protection tool designed to make source code significantly harder to read, inspect, copy, and reverse engineer.

It provides multiple protection levels, different payload modes, optional expiration dates, and hardware-based execution restrictions.

Obscura may help protect your code against most common inspection and extraction attempts. However, no protection or obfuscation method can guarantee complete security. Determined individuals may still find ways to analyze or recover parts of protected code.

---

1. Basic Usage

To protect a Python file:

python Obscura.py "file.py"

This uses the default settings:

- Protection Level: "ultra"
- Payload Mode: "universal"
- Output: Automatically generated

You can also specify your preferred settings using the options below.

2. Protection Levels

Obscura provides three protection levels:

Normal

python Obscura.py "file.py" -l normal

The standard protection level.

- Applies the base code-protection process.
- Keeps additional transformations relatively limited.
- Does not enable the stronger control-flow and integer transformations used by higher levels.
- Suitable when a lighter protection configuration is preferred.

High

python Obscura.py "file.py" -l high

An enhanced protection level.

- Enables additional code transformations.
- Applies stronger handling to integer values and conditional logic.
- Supports function sharding.
- Uses additional transformations to make direct code inspection more difficult.

Ultra

python Obscura.py "file.py" -l ultra

The highest available protection level.

- Enables the most extensive transformation configuration.
- Includes local-variable renaming and statement flattening.
- Enables advanced control-flow and integer transformations.
- Uses stronger attribute handling.
- Supports function sharding.

Ultra is the default level, so you do not need to specify "-l ultra" unless you want to make the setting explicit.

---

3. Payload Modes

Obscura supports two payload modes.

Universal Mode

python Obscura.py "file.py" -m universal

The default payload mode.

- Stores the protected program in a source-based payload format.
- Does not use Python's "marshal" format for the inner payload.
- Intended as the general-purpose mode.

Bytecode Mode

python Obscura.py "file.py" -m bytecode

An alternative compiled-payload mode.

- Compiles the protected Python source into Python bytecode.
- Uses Python's "marshal" serialization.
- Embeds the Python version information in the payload.
- Compatibility may depend on the Python version used to generate and execute the protected file.

Note: Bytecode mode is not a universal compatibility guarantee. Test the generated file in its intended environment.

---

4. Command-Line Options

Option| Description
"file.py"| Input Python file to protect.
"-h" / "--help"| Display the command-line help.
"-o" / "--output"| Specify a custom output file path.
"-l" / "--level"| Select a protection level.
"-m" / "--mode"| Select a payload mode.
"-e" / "--expire"| Set an optional UTC expiration date.
"-w" / "--hwid"| Restrict execution to a specified hardware ID.
"--show-hwid"| Display the current machine's hardware ID prefix.

Output File

By default, the output filename is generated automatically using the input filename and the "_dn.py" suffix.

To specify a custom output:

python Obscura.py "file.py" -o "protected.py"

Expiration Date

Set an optional expiration date:

python Obscura.py "file.py" -e 2027-12-31

- Date format: "YYYY-MM-DD"
- Expiration is evaluated using UTC time.
- The protected program exits after the specified expiration date.

Hardware ID Protection

To restrict execution to a specific machine:

python Obscura.py "file.py" -w YOUR_16_CHARACTER_HWID

The hardware ID must be a 16-character SHA-256 prefix.

To display the current machine's hardware ID:

python Obscura.py --show-hwid

Use the displayed value with the "-w" option.

This restriction is based on the machine's system node name and architecture. Changes to those identifiers may affect authorization.

---

5. Combined Examples

Ultra + Universal:

python Obscura.py "file.py" -l ultra -m universal

High + Bytecode:

python Obscura.py "file.py" -l high -m bytecode

Normal + Custom Output:

python Obscura.py "file.py" -l normal -o "result.py"

Ultra + Expiration Date:

python Obscura.py "file.py" -l ultra -e 2027-12-31

Ultra + Hardware Restriction:

python Obscura.py "file.py" -l ultra -w YOUR_16_CHARACTER_HWID

Full Configuration Example:

python Obscura.py "file.py" -l ultra -m bytecode -o "protected.py" -e 2027-12-31 -w YOUR_16_CHARACTER_HWID

---

6. Help Command

To display all available options directly in the terminal:

python Obscura.py --help

Short version:

python Obscura.py -h

If no input file is provided, Obscura will interactively ask for the target Python file path.

---

7. Important Notes & Disclaimer

- Always keep an untouched backup of your original source code.
- Test the protected output before distributing or deploying it.
- Different Python environments may behave differently, especially when using Bytecode mode.
- Some applications may require compatibility testing after protection.
- Hardware restrictions depend on machine identifiers and should be tested before distribution.
- Expiration dates use UTC, not the local system's displayed timezone.
- Obfuscation makes code analysis more difficult; it does not make reverse engineering impossible.
- No guarantee is provided against copying, unauthorized analysis, extraction, or reverse engineering.
- The developer is not responsible for compatibility issues, execution failures, or misuse of generated files.

Final Statement

Obscura is designed to add an additional layer of protection to your Python projects.

It can make your source code considerably more difficult to inspect and understand, but it should never be treated as an absolute security solution.

Protect your work. Keep your original source safe. Test before distribution.

---

Obscura.py — Python Code Protection Tool
Documentation updated: December 5, 2026.

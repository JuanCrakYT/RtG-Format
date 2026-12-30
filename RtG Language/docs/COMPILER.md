# Compiler

The pipeline is lexer → parser/AST → resolver → compiler → RtG-Format. The resolver will validate identifiers, schema metadata, connections, properties and attachments before the compiler emits a JSON build. This pipeline is implemented in `rtg_language/`. Run `python cli/main.py <file.rtg> -o <build.json>` from the `RtG Language/` folder; without `-o` the build is printed to stdout.

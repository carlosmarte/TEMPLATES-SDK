# NodeJS-SDK spec, v1

An instruction set that lets any LLM or coding agent scaffold a Node.js/TypeScript SDK project. It is derived from the guide "V2: How to create an SDK project, step by step".

## Files

| File | Purpose |
|---|---|
| `SPEC.md` | The instruction. Self-contained: it restates every rule of the guide with its ID, then defines the files to generate and the checks that prove the result. |
| `sdk.inputs.example.yaml` | Example of the inputs the spec needs. Copy it to `sdk.inputs.yaml` and edit. |

## How to use it

1. Copy `sdk.inputs.example.yaml` to `sdk.inputs.yaml` and fill it in for your provider.
2. Give the model both files with a prompt such as:

   > Follow SPEC.md exactly, using sdk.inputs.yaml as the inputs. Generate the scaffold in the current directory and finish with the report from section 11.

3. Read the report. Any `FAIL` or `NOT RUN` line means the scaffold is not done.

A model with file and shell tools writes the workspace and runs the exit checks itself. A model without tools emits every file as a labelled code block (SPEC section 2.2) and marks the checks `NOT RUN`; run `make install && make ci` yourself afterwards.

## What you get

A workspace with a shared core package, a generator and template, repo checks, a CI workflow, and one SDK package whose layout, public contract, configuration, secrets handling, test harness, examples and docs are in place. Capability bodies are honest stubs marked `TODO(step-7)`. Nothing is published.

## Limits of this spec

The guide is a one-page overview and refers to material it does not contain: the V1 documents, the V1 README blueprint and the enhancement cards (S1 to S12, F1 to F12). SPEC section 12 lists each such gap and the default chosen for it. If you have the V1 documents, hand them to the model with the spec; they take precedence over the defaults.

## Versioning

This folder is `v1`. Edits that keep the approach bump the spec version in the header of `SPEC.md`. A new `vNNN` folder is for a rewrite only (T9).

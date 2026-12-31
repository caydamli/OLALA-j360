# Origin and changes

j360 is an independently modified distribution of [OVHaiLLM/Olala-v1.0-mini-7A1B](https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B). OVH LLM SAS developed and trained the original model. The j360 project is independent and claims no endorsement by OVHai LLM or the Qwen project.

| File or component | Origin and status |
|---|---|
| `j360.ola` | Modified by the j360 project. Weight representation, model computation and file format differ from the publisher’s checkpoint. The distribution also has a new file header. |
| Windows runtime and interface | Independent j360 application. The archive includes compiled inference components, a Python launcher and a local chat interface. |
| `reference/upstream/tokenizer.json` | Unchanged Qwen-derived tokenizer from the upstream distribution. |
| `reference/upstream/chat_template.jinja` | Unchanged upstream file. The application adapts training-only template annotations in memory for local use. |

The source checkpoint revision is `8528ab5107fb64fd5f8e74d57cfa9d8dfa81d1d7`. Its original SHA-256 is `99a208e1b45a4677ac1ce2eeaeb45150aa3c28aac173df3d22dc7985e9356442`.

[NOTICE](NOTICE) preserves upstream credits. [Apache License 2.0](LICENSE-Apache-2.0.txt) applies to the upstream material. The [j360 Community License](LICENSE) applies to the project’s own licensable contributions. Python dependencies are installed separately under their respective licenses.

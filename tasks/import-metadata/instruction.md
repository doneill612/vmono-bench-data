PEP 794, Import Name Metadata, has been accepted. It adds the `Import-Name` and `Import-Namespace` core metadata fields, core metadata version 2.5, and the `import-names` and `import-namespaces` keys of the `[project]` table in `pyproject.toml`. Support it in our libraries, as the PEP specifies: reading the new `pyproject.toml` keys, validating names, and reading, validating and writing the new core metadata fields.

Where the PEP leaves a detail open, follow these conventions:

- In Python, the fields are attributes and dictionary keys named `import_names` and `import_namespaces`. Each holds a list of the strings as written, `; private` included.
- An absent field or key is `None`. An empty `Import-Name` field and `import-names = []` are both an empty list, and an empty list is written out as an empty `Import-Name` field.
- Metadata that sets either key is version 2.5 unless a version is given explicitly.
- Invalid names are reported the way each library already reports invalid metadata.

Commit your work.

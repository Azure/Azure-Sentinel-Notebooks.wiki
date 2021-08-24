We've seen this happen intermittently. Using !pip install pkg will install correctly in one
environment but then does not install in the other. The package cannot be imported
and used in the second environment.

Avoid using !pip install... to install packages in AML notebooks. Instead, use one of the following options:

Use the %pip line magic within a notebook.
```python
%pip install --upgrade msticpy
```

Install from a terminal.
Open a terminal in Azure ML notebooks and run the following commands:
```bash
conda activate azureml_py38
pip install --upgrade msticpy
```
Close the terminal and restart the kernel.
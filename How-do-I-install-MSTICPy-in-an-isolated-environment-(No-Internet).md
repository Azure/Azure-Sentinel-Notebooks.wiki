The problem here is needing to access PyPI for the MSTICPy package and its dependencies.

The solution is to create an archive of the required files, then move this archive to a
location accessible to the offline hosts/VMs.

1. Download a copy of requirements-all.txt from https://github.com/microsoft/msticpy.
2. Create a folder to store the downloaded packages

Linux
```bash
md mp-packages
```
Windows
```bash
mkdir mp-packages
```

3. Create the package archive
```bash
python -m pip download -r requirements.txt -d ./mp-packages
```

4. (optional) Bundle the package contents into a single file

Linux
```bash
tar cvfz mp-packages.tar.gz mp-packages
```
Windows
```bash
tar -cf mp-packages.tar mp-packages
```

Now move the tar file to a location accessible from the isolated hosts.
1. Unpack the archive

Linux
```bash
mkdir mp-packages
cd mp-packages
tar zxvf mp-packages.tar.gz
```
Windows
```bash
mkdir mp-packages
cd mp-packages
tar -xf mp-packages.tar
```
2. Use the `-f` flag to point pip at the package archive
```bash
python -m pip install -f . --no-index msticpy[all]
```

If you are making the package archive path available via HTTP or SMB share, 
substitute the URL or share path for the "." in the above example:
```bash
python -m pip install -f http://pkg-host/mp-packages --no-index msticpy[all]
```

```bash
python -m pip install -f \\pkg-host\mp-packages --no-index msticpy[all]
```
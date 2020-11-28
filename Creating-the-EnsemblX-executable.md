### Terminal Commands for Compiling to `*.exe` with pyinstaller
#### 1. Run the following pyinstaller command to package all the required information into the final directory with the executable application:
```
pyinstaller --onedir --noconsole --add-data="data/barlex_clean_df.csv;data" --add-data="images/ensemblx_icons.ico;images" --add-data="README.md;." --add-data="LICENSE;." --icon="images/ensemblx_icons.ico" --name="EnsemblX" ensemblx.py
```
#### 2. Navigate to the new `dist` folder and right-click the `EnsemblX` folder. Then do: `Send to > Compressed (zipped) folder`
#### 3. Add version tag to the new compressed zip folder. In the case of EnsemblX v2.0.0: `EnsemblX-v2.0.0.zip`
#### 4. Move and distribute the file as needed.
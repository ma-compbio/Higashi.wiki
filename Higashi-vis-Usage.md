# Configure the Higashi-vis
To launch the visualization tool, first create a `visual_config.JSON` file under the `config_dir`. 
The directory structure should be
```
 .
 ├── Higashi
 │   ├── Code
 │   └── config_dir
 └──     └── visual_config.JSON
```
The `visual_config.JSON` file has the following content:
```JSON
{
  "config_list": [
    {PATH1},
    {PATH2},
  ]
}
```
# Launch the service

After configuring the parameters, just run the following commands
```bash
cd Code
bokeh serve --port={PORT} --address=0.0.0.0 --allow-websocket-origin=*:{PORT} Higashi_vis/
```
Finally, open a browser and go to `{IP}:{PORT}/Higashi_vis`. If you are running the program with a PC, the `{IP}` can just be localhost. If you are running this on a server, `{IP}` would be the ip address of the server. 
Notably, the server itself should allow accession of this `{PORT}`.
If you see the following interface, you have successfully launched the visualization tool.
![figs/screen.png](https://github.com/ma-compbio/Higashi/blob/main/figs/screen1.png)

# Navigate the analysis results

(in progress)
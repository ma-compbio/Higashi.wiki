<img src="https://github.com/ma-compbio/Higashi/blob/main/figs/logo_vis2.png" align="right"
     alt="logo" width="290">
     
In Higashi, we also implemented a **visualization tool** which helps the users enjoy Higashi better. The visualization tool allows interactive navigation of the scHi-C analysis results and is implemented based on [bokeh](https://docs.bokeh.org/en/latest/index.html).

# Configure the Higashi-vis
To launch the visualization tool, first create a `visual_config.JSON` file under the directory `config_dir`. 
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
where `{PATH1}`, `{PATH2}` is the path to the Higashi configuration files that you before (See details [here](https://github.com/ma-compbio/Higashi/wiki/Higashi-Usage#step-1-configure-the-parameters))

# Launch the service

After configuring the parameters, just run the following commands
```bash
cd Code
bokeh serve --port={PORT} --address=0.0.0.0 --allow-websocket-origin=*:{PORT} Higashi_vis/
```
Finally, open a browser and go to `{IP}:{PORT}/Higashi_vis`. If you are running the program with a PC, the `{IP}` can just be localhost. If you are running this on a server, `{IP}` would be the ip address of the server. 
Notably, the server itself should allow accession of this `{PORT}`.
If you see the following interface, you have successfully launched the visualization tool.

**Note**: Higashi-vis will be updated with more features and bug fix. So the interface could change frequently. Please contact me or raise an issue with questions and suggestions about Higashi-vis.

![figs/screen.png](https://github.com/ma-compbio/Higashi/blob/main/figs/screen1.png)

# Navigate the analysis results

See [here](Navigate-the-analysis-results) for details.

**Warnings:** There are a lot of gifs for detailed instructions. It could take some time to load the whole page depending on the network you are using. Also, the size of the gifs are not friendly for mobile user. Please browse the page on devices with large screens.
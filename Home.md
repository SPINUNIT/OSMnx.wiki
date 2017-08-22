# metMorphology Space


## INSTALL OSMnx
- Download and install Python on your laptop
- Download Miniconda

For Mac users

    Place it in your user directory (eg. MAC HD/users/cerrone)
    - Raname it miniconda.sh
    - Open your Terminal
    - Command:`bash miniconda.sh`
    - Press enter multiple times to accept terms and condition and type
    *yes* anytime it’s asked by the interface 


- Installing the Conda packages - If you are using Windows you need to run this in Anaconda “As Administrator“. 


    Command: conda config --add channels conda-forge

then

    conda update --all --yes


- Installing OSMnx
    conda install osmnx notebook

When asked to proceed, press Y


- Running the code.
    jupyter notebook

This will open your internet browser where you can add the code to get the network


- On the online interface click on New > Python 3 


## Downloading street network


    import osmnx as ox
    %matplotlib inline
    
    ox.config(log_file=True, log_console=True, use_cache=True)
    
    G = ox.graph_from_bbox(61.73, 61.27, 24.51, 23.08, network_type='drive', simplify=True)
    G_projected = ox.project_graph(G)
    fig, ax = ox.plot_graph(G_projected, node_size=0, edge_linewidth=0.1, save=True, filename='helsinki_region_simplified')
    
    ox.save_graph_shapefile(G, filename='helsinki_region_simplified', folder=None, encoding='utf-8')

This will download only car streets. Advised only for large regions

    network_type='drive'

This will download only the pedestrian network

    network_type='walk'

Bounding box coordinates are expressed as North lat, South lat, East lon and West lon

For the purpose of our research we are going to use the whole network 

Turku
60.57, 60.32, 22.74, 21.90

Tampere
61.73, 61.27, 24.51, 23.08

Helsinki
60.46, 60.08, 25.42, 24.27


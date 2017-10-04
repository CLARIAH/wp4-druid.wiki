# Why Druid?
Researchers in social economic history often store data on their personal computers, making it very hard to share datasets. In CLARIAH we transpose those datasets to Linked Data and save them on Druid. Druid is of interest to you, if you want to extract data from existing Linked Data or if you want to upload your own Linked Data and connect it to other Linked Data(sets). Druid is like a triple store (a server), but allows for bigger storage and quicker retrieval than most other triple stores. Druid is connected to Anansi, allowing general purpose datasets to be retrieved through Anansi. 

# Getting started
To get started, browse in Chrome, Firefox or Safari to [https://druid.datalegend.net](https://druid.datalegend.net/)

## Register (on first use only)
The first time you visit Druid, you'll have to register. ![Druid register](https://github.com/CLARIAH/wp4-druid/blob/master/druid_register.png) Enter an account name (your name or a nickname), your email address and a password, and click register. 

If you get a response, such as `The domain of this email address does not belong to a registered customer.` ,please request an account via richard\<dot\>zijdeman\<at\>iisg\<dot\>nl. 

## Login (2nd and subsequent uses)
If you created a login (see above) you can use your credentials to login to Druid. ![Druid Login](https://github.com/CLARIAH/wp4-druid/blob/master/druid_login.png) After login you should see something like below. On top it should list your account name and below that it will list any datasets you created. ![Druid datasets](https://github.com/CLARIAH/wp4-druid/blob/master/druid_datasets.png)

# Add dataset (obligatory)
Even if you just want to work with data by others, the first step is to create a dataset by clicking on the orange button 'add dataset' (left side, just above the middle of the screen). You will then see a popup screen like below: ![Adding a dataset](https://github.com/CLARIAH/wp4-druid/blob/master/druid_add_dataset.png)
You are asked to name your dataset and provide a description. While the latter is optional, proper documentation is key in data management and we strongly encourage you to provide elaborate descriptions.
You will also need to decide who can access your dataset:
* Private: only those who you have given explicit access, have access to the dataset
* Internal: any person registered with Druid has access
* Public: anyone browsing Druid has access
When done you click 'add dataset' in the lower right corner to confirm your choices.


## Uploading your own data
After you have clicked on 'add dataset' you will be presented the following screen:
![Uploading files](https://github.com/CLARIAH/wp4-druid/blob/master/druid_upload_files.png)

Click the 'choose files' button to upload your triples and select a single or multiple files to upload. You can upload .ttl, .nq files and basically any other file extension from the turtle family, both compressed and uncompressed. While uploading the cloud with arrow icon will turn blue to indicate upload progression. 
Next you can decide to upload more files or 'start' the unpacking and indexing process. If you uploaded the wrong files you can click 'clear files' at this stage, otherwise click 'start' to continue the process. Depending on the size of your data you will again see the unpacking and indexing icons turn blue to indicate progression. With very small data you might miss this step and you'll immediately see the result of your upload:
![Dataset view](https://github.com/CLARIAH/wp4-druid/blob/master/druid_dataset_view.png)

## Importing data from others on Druid
In addition to, or just to begin with, you can choose to add data from others to your dataset. In the left pane, click imports:
![Importing datasets from others](https://github.com/CLARIAH/wp4-druid/blob/master/druid_import.png)

Next, type a name of the person you want to upload data from. Click the small grey arrow down to get a list of people registered with Druid. Then click on 'Name of the dataset' just below and select a dataset from the dropdown menu. Repeat this process if you want to import multiple datasets.

## Browsing your data
The left pane provides you information on the status of your dataset, e.g. the number of graphs you imported. To get an overview of your data, click 'graphs' in the left pane and see which data you have uploaded and imported. By clicking on the name of the graph (in blue), you get an overview of that specific graph. 

To reduce the length of URI's double click on them and create prefixes. You can also 'slice' (subset) your data by moving a subject, predicate or object to the empty boxes on top. Subjects, predicates and objects, need not be moved to the empty boxes in their own column: e.g. you could move a predicate to the subject box, indicating you want to select that part of the data where the chosen predicate is a subject.

## Querying your data
To query your data we first need to create a container. In the left panel click 'containers'. Next click the orange 'create container' button on top of the screen. A new window will popup:
![Create container](https://github.com/CLARIAH/wp4-druid/blob/master/druid_create_container.png)

Enter a name for your container and select a container type and container size. At the time of writing container type and size are fixed at respectively 'OpenLink Virtuoso' and 'Extra small'. Then click 'create container' (bottom right) to execute your selection for the container. You should see something similar to the image below:
![Example container](https://github.com/CLARIAH/wp4-druid/blob/master/druid_container_example.png)

You should see a small green blinking light, indicating the container is starting up. If the green 'light' stops blinking the container is ready for use and the text 'running' appears just right of the green 'light'. If you click on 'show controls' you are able to stop your container or even delete it if you no longer use it. Please, be considerate to the environment: stop your container if you are not using it.

To run a query, click on the blue 'show' button to the right of your screen. This will take you to a [YASGUI](http://yasgui.org) instance. YASGUI is very friendly SPARQL editor, because it, for example, helps you detecting errors and adds common prefixes. The screen will contain a basic query. To execute the query, click on the black and white button on the top right:
![Yasgui in Druid](https://github.com/CLARIAH/wp4-druid/blob/master/druid_yasgui.png)


# Miscellaneous features (to be completed)
## User Settings
## Creating an organization
## API calls
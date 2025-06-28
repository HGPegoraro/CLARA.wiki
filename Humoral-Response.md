- `Import Excel`: Select the plates to be analyzed, after which the data will be mirrored on a plate containing the identification of the wells and their concentrations.

- `96-well plate`: Interface that allows the user to select wells.

- `Select Plate`: Select between the plate imported by the user.

- `Replica Mode`: Selection of how many replicates were established by the user.

- `Days Configuration`: Allows the user to define the number of days used in the experiment.

- `Select the Day for Assignment`: Selects the day corresponding to each group selected on the plate.

> [!NOTE]
> Assign the days as "Day X" so that it appears correctly on the graph 

- "Update Days List": Updates the days that can be selected if the user changes these values in the previous assignment.

- `Test Name`: Allows the user to select more than one plate that may contain equal groups, but do not belong to the same test (e.g., IgG1 and IgG2a).

- `Group`: Defines the name of the selected group on the plate, which is added to the plate after selecting `Add Group`.

> [!NOTE]
> The "Groups" and "Days" are also listed in each selected well and can be found just below the table for easy identification.

- `Set Blank`: Sets the selected wells as Blank.

- `Remove Selected Group`: Removes the selected group from the formula that performs the graph assembly.

- `Save Project`: Save assignments made up to that point, allowing you to resume work with `Load Saved Project`.

- `Dynamic Graph`: A graph that updates in real-time the selection of `Filter by Test Type`, `Select Groups for Graph`, and `Drag the groups to define the order in the graph` with the `Y-axis Scale` option on the side, allowing the user to choose the maximum value of the Y-axis displayed in the graph.

- `Final Graph`: View the graph with the parameters mentioned above for download in PNG, PDF, or TIFF format.

- `Select Graph for Display`: Shows which graph will appear in the `Final Graph`.

- `Remove Selected Graph`: Allows removal of the graph displayed in `Select Graph for Display`.

- `Filter by Test Type`: Allows selection of which test will be used in the graph assembly.

- `Graph Name`: Defines the name that will appear on the `Final Graph` after the user selects `Add Graph`.

- `Select Groups for Graph`: Where the user defines which groups will be presented in the graph.

- `Drag the groups to define the order in the graph`: Allows the user to define the order in which the data will be presented in the graph.

- `Method of Statistical Analysis`: Allows the user to choose between a `Two-Way ANOVA`, `One-Way ANOVA`, and `Kruskal-Wallis` analysis

- `Style of Significance`: Visual demonstration of significance between "Letters" or "Asterisks"

> [!NOTE]
> The `Normality Diagnosis` is an optional function that shows whether the groups defined on any specific day are within normality, which are downloaded into a folder named `normality_diagnosis`.

- `Width x Height`: Allows you to define a specific size, in pixels, of the graph that will be downloaded. Default values are `1000` x `500`.
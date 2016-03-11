The DeDop GUI shall enable users to easily operate the GPP and to analyse its input, breakpoint, and output data products.

The GUI shall be dynamically extensible by plugins. Dynamically means: adding extensions without modifying or recompiling the DeDop code base. Developers write extensions and create distributions. Users install the distributions and find the extensions in the DeDop GUI.

The following extension points shall be taken into account (sorted by priority):
* Data views;
* Actions;
* Tool windows; 
* Preference pages.

*Data views* are used to display selected variables and metadata of data products. It includes the display of plots, tables, diagrams, and images used for the analysis for the data. Views are opened e.g. by double clicking nodes or by selecting a corresponding *view action* from a context menu.

*Actions* are the fundamental building blocks of any GUI applications. They are executed when users click on menu entries and toolbar icons.

*Tool windows* are supplementary windows that provide extra functionality for a given context such as editors, control panels or information displays. They can be opened and closed, are restored when the application is exited and restarted. In opposite to a data view, they can remain open, even if the actual data products are closed.

*Preference pages* are panels in the "options" or "user preferences" panel. The support other extensions by persistent user-defined settings.

The ability to add new data views is considered most important as users may have their preferred way of displaying and representing data for their special analysis needs. 

It is assumed that most scientists utilize the [matplotlib](http://matplotlib.org/) library for their analyses, so DeDop must be able to display [matplotlib figures](http://matplotlib.org/api/figure_api.html) in the widgets offered by the a given GUI library.

Of second order priority is the ability to add new actions, tool windows and preference pages.


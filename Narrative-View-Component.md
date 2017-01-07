_this process defines the data for the map and provides configuration for the map and layers within it_
## PreReqs
do the following before adding the Narrative view
1. Define the Query for WKT
1. Add and Define the Static View with bics-map library

## Add the Narrative View to your Analysis
1. Set the View to evaluate as HTML

## Define the Prefix
this is where you will start the javascript tag for your bics-map and create a data array for use in your view
1. add a script tag
2. set the number of rows to read to the max number of elements you want displayed in your map. Anything over 5k will be noticeably slow and may crash mobile devices


## Define the Narrative (Data Array)
this is a key step that populates the data array for the bics-map

## Define the Postfix
this is where you will define the settings for your bics-map

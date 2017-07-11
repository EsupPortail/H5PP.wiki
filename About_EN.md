# Database and variables
## Variables

<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr>
     <tr>
         <td>H5P_URL</td>
         <td>text/url</td>
         <td>Base url for H5PP. The same as chooses in the urls.py file but starting with a '/'. All pages related to H5PP begin with this address.</td>
         <td>'/h5p/'</td>
     </tr>
     <tr>
         <td>H5P_LANGUAGE</td>
         <td>text/languagecode</td>
         <td>The language for the plugin and contents type. The language of the plugin are available in english or french. Contents type have many languages, the translation of the contents come from the original H5P plugin.</td>
         <td>'en'</td>  
</tr>
    <tr>
         <td>H5P_EXPORT</td>
         <td>text/path</td>
         <td>If specified, enable export of h5p contents (.h5p file format). Designates a folder to store exports begin with '/' and end by '/'.</td>
         <td>'/exports/'</td>
    </tr>
    <tr>
         <td>H5P_SAVE</td>
         <td>number/seconds or boolean</td>
         <td>Value 0 or above if enabled. False is disabled. Content state are saved every specified seconds.</td>
         <td>30</td>
    </tr>
         <td>H5P_DEV_MODE</td>
         <td>number</td>
         <td>Value 0 or 1. Activate the development mode. <b>IN BETA, this feature should be deactivate for the moment</b></td>
         <td>0</td>
    </tr>
    <tr>
         <td>BASE_URL</td>
         <td>text/address</td>
         <td>The hostname of your server. <b>Must be specified.</b> </td>
         <td>'http://localhost:8000'</td>
    </tr>
</table>
    
## Database
_Taken from official H5P documentation._

<table>
     <tr>
         <th>Name</th>
         <th>Description</th>
     </tr>
     <tr>
         <td>h5p_contents_libraries</td>
         <td>Connects the Content to multiple Libraries which are required by the content. This is essentially a cache, but it makes it a whole lot easier to find out which files you must load when displaying the content.</td>
     </tr>
     <tr>
         <td>h5p_libraries</td>
         <td>Represents a JavaScript library(/Content Type), e.g. H5P.MultiChoice.</td>
     </tr>
     <tr>
         <td>h5p_libraries_libraries</td>
         <td> Represents a requirement to another Library, e.g. H5P.MultiChoice requires H5P.JoubelUI.</td>
     </tr>
     <tr>
         <td>h5p_libraries_languages</td>
         <td>Represents an available translation for the given Library, e.g. the Italian translation for H5P.MultiChoice.</td>
     </tr>
     <tr>
         <td>h5p_contents</td>
         <td>Represents an instance of a Content Type(JavaScript library). It will hold the start parameters needed and a reference to the Library.</td>
     </tr>
     <tr>
         <td>h5p_points</td>
         <td> Simple tracking of how many points the User scores on each content. Not really required, but very nice to have.</td>
     </tr>
     <tr>
         <td>h5p_content_user_data</td>
         <td>Keeps track of different user data for each content, e.g. it can store the previous content state so that the user may resume where he left off. Not really required either.</td>
     </tr>
     <tr>
        <td>h5p_events</td>
        <td>Represent the log of the activity from H5PP</td>
     </tr>
</table>

  



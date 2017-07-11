# Base de données et variables
## Variables

<table>
     <tr>
         <th>Nom</th>
         <th>Valeur(s)</th>
         <th>Description</th>
         <th>Defaut</th>
     </tr>
     <tr>
         <td>H5P_URL</td>
         <td>text/url</td>
         <td>Url de base pour H5PP. La même que définit dans le fichier urls.py mais commençant par un '/'. Chaque pages relatives à H5PP commencent par cette addresse.</td>
         <td>'/h5p/'</td>
     </tr>
     <tr>
         <td>H5P_LANGUAGE</td>
         <td>text/languagecode</td>
         <td>Le langage du plugin et des types de contenus. Le langage du plugin est disponible en anglais ou en français. Les types de contenus disposent de plusieurs langages, la traduction de ces contenus provient du plugin original H5P.</td>
         <td>'en'</td>  
    </tr>
    <tr>
         <td>H5P_EXPORT</td>
         <td>text/path</td>
         <td>Si spécifié, active l'exportation des contenus h5p (format de fichier en .h5p). Désigne un dossier où stocker les exportations. Commence par '/' et se termine par '/'.</td>
         <td>'/exports/'</td>
    </tr>
    <tr>
         <td>H5P_SAVE</td>
         <td>number/seconds or boolean</td>
         <td>Valeur de 0 ou supérieure si activée. False si desactivée. L'état du contenu visionné est sauvegardé selon le montant de secondes spécifiés.</td>
         <td>30</td>
    </tr>
         <td>H5P_DEV_MODE</td>
         <td>number</td>
         <td>Valeur de 0 ou 1. Active le mode développement. <b>EN BETA, cette fonctionnalité doit être désactivé pour le moment</b></td>
         <td>0</td>
    </tr>
    <tr>
         <td>BASE_URL</td>
         <td>text/address</td>
         <td>Le nom d'hôte de votre serveur. <b>Doit être renseigné !</b></td>
         <td>'http://localhost:8000'</td>
    </tr>
</table>
    
## Base de données
_Tirée de la documentation officielle d'H5P._

<table>
     <tr>
         <th>Nom</th>
         <th>Description</th>
     </tr>
     <tr>
         <td>h5p_contents_libraries</td>
         <td>Relie un contenu avec de multiples librairies qui sont requises par le contenu. C'est essentiellement un cache, mais cela rend plus simple la recherche des fichiers qui doivent être chargés quand on affiche un contenu.</td>
     </tr>
     <tr>
         <td>h5p_libraries</td>
         <td>Représente une librairie JavaScript(/Content Type), e.g. H5P.MultiChoice.</td>
     </tr>
     <tr>
         <td>h5p_libraries_libraries</td>
         <td>Représente une dépendance entre librairies, e.g. H5P.MultiChoice a besoin d'H5P.JoubelUI.</td>
     </tr>
     <tr>
         <td>h5p_libraries_languages</td>
         <td>Représente une traduction disponible pour une librairie donnée, e.g. la traduction italienne pour H5P.MultiChoice.</td>
     </tr>
     <tr>
         <td>h5p_contents</td>
         <td>Représente une instance d'un type de contenu(Librairie JavaScript). Cela fournit les paramêtres de démarrage nécessaire et une référence vers la librairie.</td>
     </tr>
     <tr>
         <td>h5p_points</td>
         <td>Simple suivi du montant de points des utilisateurs sur chaque contenus. Pas réellement obligatoire, mais très utile à avoir.</td>
     </tr>
     <tr>
         <td>h5p_content_user_data</td>
         <td>Garde un suivi des différentes données utilisateurs sur chaque contenus, e.g. cela peut contenir sa progression sur un contenu précédent qu'il a consulté. Pas réellement obligatoire non plus.</td>
     </tr>
     <tr>
        <td>h5p_events</td>
        <td>Représente un historique des activités propre à H5PP.</td>
     </tr>
</table>
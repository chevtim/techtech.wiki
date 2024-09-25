# Installer le rôle File and Storage
1. Aller dans le Gestionnaire de serveur.
2. Clique sur Gérer en haut à droite puis sur Ajouter des rôles et des fonctionnalités.
3. Choisis Installation basée sur un rôle ou une fonctionnalité, puis Suivant.
4. Sélectionne ton serveur cible et clique sur Suivant.
5. Dans la liste des rôles, coche File and Storage Services et ses sous-services (comme Serveur de fichiers).
6. Clique sur Suivant, puis Installer.
7. Une fois l'installation terminée, clique sur Fermer.

# Créer la partition R:/
1. Ouvrir l'outil de gestion des disques :
2. Clique droit sur le menu Démarrer et choisis Gestion des disques.
3. Clique droit sur l’espace non alloué, mettez lui un espace de 100GB.
4. Formaté le en NTFS et mettez lui la lettre R:/.
5. Nomme la partition DATA.
![image](https://github.com/user-attachments/assets/fc8189e8-d29e-4c55-b1a8-9c824a575716)

# Créer des dossiers partagées
1. Ouvre l’explorateur de fichiers et accède à la partition D:/.
2. Crée un dossier pour chaque département : Admission, RH, Direction, Développement, Support, IT.
3. Clique droit sur chaque dossier (par exemple Admission), choisis Propriétés.
4. Va dans l’onglet Partage, clique sur Partager et ensuite sélectionner Avancé.
5. Ajouter les groupes et mettez les permission.
> ![image](https://github.com/user-attachments/assets/89ffb505-8e70-4a15-8b07-99d33738825e)

# Tableau des permissions
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/chevtim/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/chevtim/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{border:.5pt solid windowtext;}
.xl64
	{border:.5pt solid windowtext;
	background:#0F9ED5;
	mso-pattern:black none;}
.xl65
	{border:.5pt solid windowtext;
	background:#8ED973;
	mso-pattern:black none;}
.xl66
	{color:black;
	font-size:12.0pt;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;}
.xl67
	{text-align:center;
	vertical-align:top;
	border:.5pt solid windowtext;
	background:gray;
	mso-pattern:black none;}
.xl68
	{font-size:12.0pt;
	text-align:center;
	vertical-align:top;
	border:.5pt solid windowtext;
	background:gray;
	mso-pattern:black none;}
.xl69
	{text-align:center;
	vertical-align:top;
	border:.5pt solid windowtext;
	background:red;
	mso-pattern:black none;}
.xl70
	{text-align:center;
	vertical-align:top;
	border:.5pt solid windowtext;
	background:yellow;
	mso-pattern:black none;}
.xl71
	{background:#8ED973;
	mso-pattern:black none;}
-->

</head>

<body link="#467886" vlink="#96607D">


Département | Administration | Developpement | Support | RH | Public | IT
-- | -- | -- | -- | -- | -- | --
Administration | RW / SU | - | - | - | RW / SU | -
developpement | - | RW / SU | - | - | - | -
RH | - | - | - | RW / SU | - | -
support | - | - | RW / SU | - | - | -
Direction | RW / SU | RW / SU | RW / SU | RW / SU | RW / SU | RW / SU
IT | RO / S | RO / S | RO / S | RO / S | RO / S | RW / SU
RW = Read And Write | RO = Read Only | - = Rien |   |   |  
SUID | S = SELECT | U = UPDATE | I = INSERT | D = DELETE |   |  



</body>

</html>

Réalisé par Undarmaa







































































































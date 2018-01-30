The framework has some certain rules to classify files. These are:

app: Application related folder and files
* app/components: These are the components supported by framework templating
* app/controllers: These are the folder used to put controller files
* app/ext: This folder is used to put custom classes written by you or external classes not composer stuff
* app/filters: This is for filter files
* app/views: This is the place that twig templates are put the extension should be .html
* app/global.php: This is a blank page in order to insert uncontrolled code if neccesary
* app/routes.php: This is normally does not exists but if you create, the auto-route is closed and custom routes can be defined

config: Config files are added
* config/config.php: Framework's config file

lang: Language files are added
* The file format is to classify language parts. It is like langugage.part.php Ex: tr.auth.php, en.auth.php

public: The files are put here is served to the clients directly
* public/index.php: the default start point of framework unneccesary for you

vendor: Composer packages
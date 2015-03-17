To download the latest source code:

* open your terminal 
* create an empty directory for your project

 `mkdir ~/my_new_project_portal`

* move to a directory of your choosing

 `cd ~/my_new_project_portal`
  
* `clone` in the following sequence ```entando-core```, ```entando-components```, ```entando-archetypes```, ```entando-ux-packages``` projects:

```bash
git clone https://github.com/entando/entando-core
git clone https://github.com/entando/entando-components
git clone https://github.com/entando/entando-archetypes
```

if you want to join with ready samples of Entando based applications, you can to use ```entando-ux-packages```:

```bash
git clone https://github.com/entando/entando-ux-packages
```

* install, in the following sequence, the ```entando-core```, ```entando-components```, ```entando-archetypes``` projects:
 
```bash
cd entando-core
mvn clean install -DskipTests
```

```bash
cd entando-components 
mvn clean install -DskipTests
```

```bash
cd entando-archetypes 
mvn clean install -DskipTests
```

* create an empty directory and generate a test web application, for instance based on the Entando bootstrap archetype, and type bogus data when asked:

```bash
 $ mvn archetype:generate -Dfilter=entando-archetype-portal-bootstrap
```
otherwise, if you want to use the ready samples applications (e.g. _portalexample_), you can run ```entando ux-packages```:

```bash
cd entando-ux-packages
cd portalexample
mvn clean jetty:run
```

Finally:

* Open your browser at [http://localhost:8080/](http://localhost:8080/) (ignore the _404_ error)
* Click on the link you will find on that page

* **NOTE**: If you want to deepen how to use the Entando archetypes, visit the wiki of [entando-archetypes] (https://github.com/entando/entando-archetypes) project.
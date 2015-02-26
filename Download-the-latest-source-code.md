To download the latest source code:

* open your terminal 
* `
cd`
 to a directory of your choosing 

* `clone` in the following sequence entando-core, entando-components, entando-archetypes, entando-ux-packages projects:

```bash
git clone https://github.com/entando/entando-core
git clone https://github.com/entando/entando-components
git clone https://github.com/entando/entando-archetypes
```
or

```bash
git clone https://github.com/entando/entando-ux-packages
```

* Now install the projects:
 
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
* Create an empty directory and generate a test web application, based on the Entando bootstrap archetype, typing bogus data when asked:

```bash
 $ mvn archetype:generate -Dfilter=entando-archetype-portal-bootstrap
```

or if you want to use the ready samples of the Entando, you can install ```entando ux-packages```:

```bash
cd entando-ux-packages
cd portalexample
mvn clean jetty:run
```

Finally:

* Open your browser at [http://localhost:8080/](http://localhost:8080/) (ignore the _404_ error)
* Click on the link you will find on that page

The **Entando core**, underlying the platform, consists of three main components, entando-engine, entando admin-console, and entando portal-ui; plus a set of apps that solve specific business needs, and a series of orchestration capabilities exposed via robust APIs and consumed by each application/product.

* **entando-engine** includes all the basic core features and internal services of the platform.
* **entando admin-console**  includes basic core engine features and administration features.
* **entando portal-ui**: includes basic core engine features, administration features and presentation features.

**entando-engine** is a Maven based project defining abstract specifications of the core objects model (Java Class) such as User, Page, Content, and their implementation. It defines interfaces that can manage core services (see the core services list), for example user manager, group manager, content manager, and similar. It defines basic Content Management System (CMS) components, basic database resources, jaxb objects for Entando APIs services management. It also provides interfaces to manage integration with a wide range of applications, through REST APIs, RSS, Enterprise Service Bus, Iframes, web services,
and access to all features from a single point of entry. Furthermore, it defines interfaces for secure building and safe administration.

**entando admin-console** is a Maven based project includeing tools to manage administrative features of the core and WCMS functionalities. For instance, it provides a specific manager for administration area (ShortCut); it manages specific actions into back-office; it defines a specific REST APIs server; and it defines API OAuth servlets to protect Entando APIs.

**entando portal-ui** is a Maven based project comprising all the features/tools to create interactive web portal UIs. It consists of Front-End servlets, tools for security services to manage user access requests.

Through the entando portal-ui functionality, an end user uses interactive web portal UI to enjoy all the Entando services.

Through the entando admin-console functionality/tools, an admin user can enjoy the administration console services.

A Developer User can extend any core components (engine, admin-console, portal-ui),  not only to improve the functionalities of the core itself but also to create new extensions of the Entando platform such as: **Apps**, **Plugins**, **Bundles** [entando-components] (https://github.com/entando/entando-components).

[[https://raw.githubusercontent.com/wiki/entando/entando-core/media/images/entando_core_4.2.png|height = 600px|align=center]]

Major decoupling has occurred.

Personal utils used in Crestj
https://github.com/timpanogos/ccc-common


    ccc-tools jar - generic utilities
    ccc-db jar - generic DataAccessor interfaces/base classes
    ccc-oauth jar - generic OAuth for v1/v2 support (uses com.github.scribejava)
    ccc-wicket jar - generic wicket base application utilizing ccc-oauth
    shadowbuild - I use some parent poms for 3rd party dependency management, see buildParents.bat 



Crestj
https://github.com/timpanogos/crestj


    crest-core jar - ccc-oauth contains a generic CoreController which is extended here
    crest-da jar - implements/extends ccc-db - Declares pure Data Accessor interfaces for frameworks persistence needs.
    crest-pg-da jar - Postgres implementation of crest-da
    crest-wicket.jar - implementation/extends ccc-wicket's base application class.
    crest-web - Tomcat/jetty ready .war file.
    need-d - Leaf wicket application layer, provides custom views and custom controller as needed. 



Thus OAuth, Web Application framework, Controller (Model coupling in controllers) and DataSource's have all been abstracted and loosely coupled allowing for the likes of

Provide your own OAuth, utilize the frameworks model, view and controller
Provide your own view (Web Application framework) and likely OAuth and utilize the frameworks controller/DataSources

I have no experience with Python, but understand JPython is basically identical and can interact with java classes. I would love to see a JPython framework that is already providing OAuth and view hook up with this CrestController class and see if it can't provide your model. All I would need of you is a Base20ClientInfo implementation that provides the framework with the current SSO access_token. Your interface would then all be found in the CrestController
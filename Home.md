Design/implementation phase --- join on in!
Java Framework providing:

OAuth support


    abstract OAuth implementation
    Wicket specific OAuth implementation layer
    Crest Wicket specific OAuth implementation layer 


CoreController support


    abstract CoreController layer
    crest specific CoreController implementation
    custom app CrestController extension. 


View Support


    crest wicket specific extension layer
    custom app wicket implementation 


Model Support


    eve Service Provider Interface (SPI) Cache
    pure java interfaces declared for all xml-api and json api's, implemented by public side of SPI
    eve clients provide the service implementation of the SPI.
    read cache (updated per endpoints cached time)
    write through cache (for those sweet new crest api's, keep em coming CPP!)
    abstract DataAccessor - pure interfaces
    abstract Crest specific DataAccessor implements/extends abstract da - pure interfaces
    postgres implementation of crest da
    DA interfaces for SDE 


Eve clients (feed Eve api client cache)


    async xml api client with full implementation of all endpoints.
    async crest api client with full implementation of all endpoints. 


Event Support


    registration for OAuth state event listeners (authenticated, signedOut, refreshed)
    registration for DataAccessor state event listeners (up/down)
    registration for client state event listeners (up/down)
    registration for cache event listeners (updated, objectChanged) 


Access Control Lists (ACL)


    abstract AccessGroup
    anonymous AccessGroup implementation
    user AccessGroup implementation
    director AccessGroup implementation
    da's to support custom application Groups
    abstract Rights
    da's to assign rights to users.
    public side of SPI Cache declares required AccessGroups
    da's to share user access data with others. 


RabbitMQ and PHP Bridge
interfacing to other popular web-tier languages


This is opensource, with no expectations of payment.
see here for details on source

Open for suggestions
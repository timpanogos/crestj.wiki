This is a development box and so will be up/down and will not be a permanent situation, but if anyone wants to see the eve SOS in action feel free.

http://ec2-23-20-106-130.compute-1.amazonaws.com
http://23.20.106.130

The authentication is a dual purpose situation. First it distinguishes what pages in the application a user has rights to while they are interacting with the application. Currently the AccessGroup db table provides these groups:


    Anonymous
    User
    Directors
    extensible for custom 


There is also a Rights table which currently only has the following right


    SharedRight 


Directors will be able to create other custom groups and assign capsuleer's to those groups. Capsuleer's will be able to assign ShareRights to other capsuleers or groups that allow those individuals access to their personal (User group) information.

This trickles over to actual access rights to the public API side of the SPI Cache, verses character and corporation private. Everyone is a member of the Anonymous group (public data). An authenticated capsuleer is in the User group (character/corp). Currently at least one Director has to be configured at installation/startup to provide an individual with "Admin" rights to go from there.

I currently have a single properties file (simple name/value pairs) for configuration. When I started I only had a single app per installation in mind. For example, the applications required scopes are declared here. The Director/s are also declared here. As the cache evolved in my design, and my discovery that RabbitMQ has implementations for all of the languages our group use is available, I realized a big buy here is for multiple applications to share the cost of the server. Thus I will look at how to break up these groups/rights, and capsuleers/directors partitioned by application, and make these accessible to the app for their own restriction purposes.

So, future, not only will this be able to provide SSO/access_token and fresh async data pushed to the application but a ACL system for the application to leverage and for individual capsuleers to share with others (alts will love it)

Do note if you authenticate the system at this time, it will capture your refresh_token in the db and can/currently will continue to refresh any endpoints that are accessed by a given CharacterID. You can go to the following url to invalidate this refresh_token ... but the db is super volatile and will continue to undergo change anyway (regularly blown away).

Give it a try.
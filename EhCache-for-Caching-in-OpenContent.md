# EhCache
## Overview
Some times to cutdown on the load times of key operations, or operations that cause the user to wait longer it makes sense to cache the results of those operations to memory.  EhCache gives us the convenient ability to do this by specifying parameters of a method we should cache based on, and how much memory at max the cache should hold.  Neat!

To cache the results of a method, it must be specified in an annotation on the method, and in our ehcache.xml.  The return value of the function with then be cached, and the next call to the function with matching parameters will simply retrieve the return value from cache rather than running the function's code.

## EhCache Usage Prerequisites 
There are a few requirements that a method must meet in order for it be usable with EhCache.  It must:

* Be an implementation of an interface method.  Methods that are not defined in an interface cannot be cached using EhCache.
* The return value of the method must be Serializable, or an Array of Bytes.  For most POJO's, implementing Serializable is trival.

## EhCache Method Annotations
The only bit that needs to be added to code for EhCache to work it's magic is the `@Cacheable` annotation.  This annotation serves as an id for the XML configuration (discussed below), and allow define which method arguments the caching should be based on.  

    @Cacheable(cacheName = "oc-content", keyGenerator = @KeyGenerator (name = "SpELCacheKeyGenerator", properties = 
        @Property( name="expression", value="#key.hash(#args[1] + #args[2] + #args[3] )" )))
    public byte[] getContent(String ticket, String objectId, long lastModified, String fileExtension) throws IOException

The above is an example `@Cacheable` EhCache annotation for a `CacheImpl.java`.  It defines an cacheName / ID, "oc-content" that we'll see referenced in the XML configuration below.  It also defines which arguments to cache based on.  You'll notice that arg[0], the `ticket` is omitted, since it wouldn't make sense to cache individual entire for each session.  By contrast specifying arg[1], the `objectId` makes more sense as we'd definitely want separate cache entires for separate documents.

Should second call to the method match the arguments called out in the "expression", the cached value will be automatically returned, rather than evaluating the method.

## EhCache Configuration Options
[Coming Soon]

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

After adding the `@Cacheable` annotation in code, the final step to get your cache going

    <cache name="oc-content"
        eternal="true"
        maxBytesLocalHeap="150M"
        maxBytesLocalDisk="5G"
        memoryStoreEvictionPolicy="LRU">
        <persistence strategy="localTempSwap" />
    </cache>

Some of attributes used here are : 

`maxBytesLocalHeap` - The amount of heap memory that will be reserved for this cache.  This memory will be reserved from the tomcat's memory, which should be taken into account to ensure the cache isn't starving other memory hungery OC processes.  The cache will always attempt to use available heap space first, as it is the fastest to retrieve from.  The parameter can be defined as a numeric string in terms of Kilobytes (K), Megabytes (M) or Gigabytes (G).

`maxBytesLocalDisk` - The amount of disk memory that will be reserved for this cache.  This memory will is disk space that will be consumed on the server machine for caching.  As this is slower to retrieve from than Heap Memory, EhCache will only begin to use disk space after it has reached its maximum configured heap space.  The parameter can be defined as a numeric string in terms of Kilobytes (K), Megabytes (M) or Gigabytes (G).

`memoryStoreEvictionPolicy` - The policy used to determine which cache entry gets evacuated or downgrade from Heap to Disk when it must make space for a new cache entry.  The most common options are "LRU", "Least Recently Used" entry gets outed, and "LFU" "Least Frequently Used" entry gets outed.  

For more information of different configuration options, see : http://www.ehcache.org/apidocs/2.9/net/sf/ehcache/config/CacheConfiguration.html

## Cautions with EhCache

**Clearing out cache** - Testing methods cached with EhCache presents some challenges, as the method with not be called twice with the same values, instead seeing the second call returned directly from cache.  More difficult still the cache will persist across restarts, as tomcat will load it to disk memory when shutting down.

The two workarounds for this dilligent caching, to either: 
1. Clear out the disk cache on tomcat restart, which is done by deleting the contents of the `<TOMCAT_HOME>/temp` directory.   
2. Ensure one of the parameters used as the cache-hash (see above annotation section) that is easy to fake out or override, such as "lastModified".  When testing document transformations for example, we simply fake out a different last modified date each time we want to ensure the method is actually run.

**Memory Leaks** - Certain configuration options in our older EhCache can lead to memory leaks.  You should also be on the look out for these, and a few have been identified so far.
* We've seen problems with setting global cache maximum (limits for all caches in total).  As such you should take cache to size all your caches inidividually and ensure the total doesn't clash with your environment's memory constraints.

If you find any sources of EhCache memory leaks, please update this wiki!

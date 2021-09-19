__TLDR;__

Metamory, the Version Aware Storage System is a key-document data store specialized for storing different versions of the same document.

Key features include
- releasing (or publishing) a current version
- drafting future versions
- keeping previous versions.
- scheduled release of a document.
- a full history of a documents versions and release statuses.

## What is Metamory?

In the classical main-stream architecture the applications we design and build are stateful. This means that we always store a snapshot of the objects we deal with in our application in a data store. The snapshot represents the state of the object after the last modification. We continuously overwrite the previous state or snapshot with the newest version in the data store, since there at any one time can be only one version. In doing so, we lose the historical content of the older versions and also, there is no way of creating a draft for a future version either. For many kinds of data or content this might be more than sufficient since we are not really interested in what was before and how we did get to the point we currently are. Metamory however will handle all the different versions of data or content, and tell you what is the current version at any point in time.

### Metamory's job is to manage different versions of data or content.

The idea is that while working with data or content, several different versions will exist over time. You will probably have a current version, maybe a few previous versions and you'll be able to draft a future version without making it the current one.

To achieve this in a highly performant and scalable manner, the focus has been to keep a small set of functionality perform well and be easy to use:

1. __Retrieve the current version.__ Metamory knows which one is current, so you'll just need to know the key or name to the data.
2. __Store content at a key.__ Metamory will create a new version, still keeping older versions.
3. __Change the current version to another version.__

Metamory itself has no focus on search, relations and foreign keys, authentication and authorisation. We think these are responsibilities of the system you are developing. Metamory is just the tool for handling the versions and history. 

So, [[is Metamory a CMS (Content Management System)|is Metamory a CMS?]]?

### Main Functionality

__You can store content/data.__ None will ever be lost, even if you try to store over existing content, you'll only create a new version. History is kept, and you can yourself decide wether this new version is a draft or the current released version.

__You can store ANY kind of data.__ Plain text, HTML content, JSON, XML, images, documents and other binary data.

__You can easily retrieve the current released version of a content.__ You don't need to handle which version is the current released one. You just ask for you content (by name or id), and Metamory will get you the correct version.

__You can setup a change of current released version in the future.__ You can prepare your data, and set the release date in the future.

### So what doesn't it do?

__It doesn't handle authentication/authorization.__ This is left to you and your application. You're free to do as you want! (However, there are hooks available where needed.)

__It isn't a full fledged database.__ Its up to you how to structure your data. Metamory will handle versioning of whatever you put in it.

## Using the .NET API (Referencing the DLL)

[[How to manage content with the DLL]]

## Using the WebAPI

[[How to GET current released version of content]]

[[How to POST content]]

[[How to release (or publish) a version content]]

[[How to retrieve a list of versions for a content ID]]

[[How to GET a specific version of content]]

See also the https://github.com/Metamory/Metamory.Client project for ready made client libraries.

## ...

[[Setup and use Metamory]]

[[Naming Restrictions]]

## Notes

Currently this project only implements support for Azure Storage as its storage backend, but this should be easy to change as the storage is modular. (File system, SQL Database, No-SQL, most other cloud services)

You can use the .NET classlibrary (dll) directly, or you can use the Web API from the web project.
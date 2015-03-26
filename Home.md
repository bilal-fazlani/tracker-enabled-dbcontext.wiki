# tracker-enabled-dbcontext

## What is tracker-enabled-dbcontext?
tracker-enabled-dbcontext is a .net library based on entity framework. It is created for auditing the changes in database. This library will records new record additions, record changes & record deletions. When recording record modifications, it will audit previous and new values of the fields. It will also audit the time of change and user who changed the record.

## What are the types of tracker-enabled-dbcontext?
At present there are two flavors of tracker-enabled-dbcontext. 

### 1. TrackerEnabledDbcontext
This is the main library. It can be used with any type of .net project. For example, 
* console application
* winforms application
* web application
* windows store application
* class library

### 2. TrackerEnabledDbcontext.Identity
This library was later added to support Asp.Net Identity.

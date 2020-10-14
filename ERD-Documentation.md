# OUTFOX ERD DOCUMENTATION
## Authored Jake Tantorski and Phillip Belilovets
____________________________________________________________________________
### Users
    The User table is for a user that can use our system. The user must have a username and password along with additional personal 
    information for authenticity. This is one of the main tables because the user is who interacts with the system and can make changes to 
    other aspects of the system.
    Most of the attributes of the Users table allow the database to store general information about the users such as their name, phone 
    number, email, the city they reside in, the country they reside in, and also credentials such as the username and the hashed password
### Resources 
    The Resources table is the table responsible for dealing with all the different types of content that can be added to different user- 
    created groups. Resources can come in a variety of different types such as word documents, photo and video files, pdf files, and more. 
    Most of the attributes of the Resources table allow the database to store general information about resources such as their id, type, 
    title, description, and linkurl. Some of the other attributes in this table are mutable and creatorid which have to do with who created 
    the resource and if it can be changed after its initial creation
### GroupResources 
    The GroupResources table is an associative table that connects Resources with the Groups they are a part of.
### Groups 
    The Groups table is responsible for dealing with where different resources and notes are stored for each individual and collection of 
    users. A group is created by one user and can either be a totally private collection of resources for that individual user, or it can be 
    shared with other users which would allow them to view the resources in the group and pull resources into their own groups to edit and 
    create separate resource versions.
    The 4 attributes of the Groups table all have to do with identifying each group, general information such as the group name, and what time 
    each group is created and deleted
### GroupCategories 
    The GroupCatergory table is an associative table that connects Groups with the Categories it belongs to
### Categories 
    The Categories table is the table that deals with the overall category of a certain resource or the category of a certain group. For 
    example, some categories could be History, Science, Math, Computer Science, etc.
    This table only has 2 attributes and which are an id value associated with each category as the category name which will be preset and 
    readily available on Outfox. Categories all need to be created manually be the developers and there can be an “Other” category allowing 
    users to add connect resources or groups to categories that aren’t official yet
### CategoryTags
    The CatergoryTag table is an associative table that connects Tags with Categories in order to help identify certain aspects of a category 
    by giving more information about the category using already created tags
### ResourceTags 
    The ResourceTags table is an associative table between the Resources and Tags tables. The primary purpose of this table is to identify the 
    tag that is put on a resource, what resource the tag is put on, an id to identify the tag and when it was made, and who it was made by 
    (which is linked to User-id)
### Notes
    The Notes table is a table that users are able to write whatever thoughts a user may have about a certain resource. These notes provide an 
    insight into how other uses feel about the resource that was uploaded
    Each note must contain a name that way there is a general understanding of what it contains as well as a body to write out a full complete 
    thought on the resource
### NoteTags 
    The NoteTags is an associative table between the Notes and Tags tables. The primary purpose of this table is to identify the tag that is 
    put on a note, what note the tag is put on, an id to identify the NoteTags, when it was made, and who it was made by which is linked to 
    User id. 
### Tags
    The Tag table is the table that is used to further separate each resource, note, or category by giving a single word that relates to that 
    certain item. From there, other items that have the same tag can be collected and grouped in order to show similar items to the one that 
    has the tag
    The tag must contain a tag name or phrase that can be matched with others of the same name. In addition, a create date must also be 
    included in order to show when and who created the tag for that item

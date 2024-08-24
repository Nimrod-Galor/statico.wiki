1. Add Model to prisma schema file at /prisma/schema.prisma.
    * for more details on prisma models see: https://www.prisma.io/docs/orm/prisma-schema/data-model/models
    ** use 'npx prisma format' to check you model format.
    *** use 'npx prisma generate' to update prisma client with your new model.
    **** model name must be singular "user" not "users"

2. if you have computed filds update db.js.
    * for more details on computed fields see: https://www.prisma.io/docs/orm/prisma-client/queries/computed-fields

3. Update models Interface file at /statico/interface/modelsInterface.js.
    this file controlles the interaction of statico with the data.
    model interface is JSON
1. add new object with the name of your model as the key (mymodel: {},)
        in that new object:

        1. add new object with the name of your model as the key (mymodel: {},)
        in that new object:

        2. add "displayName".
            this is the name that will be displayed in admin side bar.
            * you can give any name you wish. usualy the ploral name of the model.

        3. add "displayFields". displayFields is an array of objects that controll what field will be displayed in admin "content list" and how.
            "key" the key name of the field as in the model
            "header" the display name of the field * can be anything
            "type" the data type of the field (*reserved for futur use)
            "linkRelation" when createing link for the field this is model you relate to. e.g to create link for "author" field you would like the relation to "User" model.
                * optional
            "filter" the linkrelation model key we select on. e.g in our "author" example we would like to select user by "id" key. so filter is "id". if we would like to select user by "email" filter would be "email".
                * required only for linkRelation.
            "filterKey" this is the field data we filter on. e.g in our "author" example if filter on id the filterKey would be "id".
            "sortRelation" this is the model field we sort on.
                * optional
            "sortKey" this is the data key we sort on.
                * required only for sortRelation

        4. add "selectFields". the "selectFields" is the select statement to send prisma and should hold all the fields you wish to interact with.
            * for more details on select fields see: https://www.prisma.io/docs/orm/prisma-client/queries/select-fields#select-specific-fields
            ** these field will not be displayed to users

        5. if you get nested fields in your DB results, add "destructur" method to flaten the results. e.g if you have a _count field your result will look like: "_count.viewers".
            you can flatten the result like this: 
            destructur: (item) => ({
                ...item,
                viewersCount: item._count.viewers,
                _count: undefined
            })
            * optional

        6. if you wish to allow user search on your content type add "filters".
            filters are used to limit search to specific model field. and prevent injection attackes.
            "name" the name of the filter. the user send the filter name and not the key!
            "key" the actual key we filter on.
            "type" the type we eccept. we validate the type befor filtering.

4. update permissions at /statico/permissions/permissions.json.
    for every role add your new model name as key with object:
        "modelName": {
            "list":     { "allow": true, "where": {} },
            "create":   { "allow": true },
            "edit":     { "allow": true, "where": {} },
            "delete":   { "allow": true, "where": {} },
            "publish":  { "allow": true, "where": {} }
        }
    set the correct permission for each role.
    * in order for permission changes to take effect you have to restart you node server.

5. update crud controller at: /statico/controlles/crudController.js.
    here you will write all the logic for your model.
    * the "list content" for the admin area is general and should work. you dont need to write it.

6. create Routes.
    for public use at /routes 
    for admin at /statico/routes
        * at very least "list" route. copy "list page" route and change "page to your content type.
    for api at /statico/routes/apiRoutes.js

7. if needed create view pages for you new content type.
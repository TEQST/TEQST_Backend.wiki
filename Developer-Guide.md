# General structure

The project is divided into three django apps `usermgmt`, `textmgmt` and `recordingmgmt`, that handle user-related, text-related and recording-related code respectively. These apps are intended to rely on each other in a hierarchical order, so `textmgmt` imports/uses `usermgmt` and `recordingmgmt` imports/uses both `usermgmt` and `textmgmt`.

In practice that hierarchy wasn't upheld strictly in the past and can be ignored when it is a hinderance, but generally grouping code based on what it is mainly related to is still maintained for the purpose of code structure. 

It could be argued that using django apps for this purpose is no longer suitable, since the apps are now barely decoupled, but it is for now maintained for backwards compatability of especially the database tables/models.

# Per app structure

Each file follows the basic structure proposed by django, where database models are kept in `models.py` files and views (which are mainly APIviews) are in `views.py`. The file `serializers.py`, holds older serializer instances, but since we found that decoupling the serializers from the views yields no real benefit, and forcefully trying to reuse serializers for multiple views causes more problems than it fixes, we moved on to declaring serializers within each view as needed. Check near the bottom of the `views.py` files for examples.

Additional files in each app (besides the django defaults) are created as necessary, one notable example is `utils.py` that is used to move long function bodies out of the other files to make them more readable and/or make those parts easily reusable.

# Other guidelines

The preferred type of classes are prewritten API views from `rest_framework.generics` and `ModelSerializer` where using them is feasible, but there are cases where they don't fit well and can be replaced by more general class-based-views and serializers, or even plain function-based-views for simple tasks.

Settings that are sensitive or instance-specific are moved from the `settings.py` file to a gitignored `localsettings.py` file. These files have respective `*` imports so code there can be written as if it was one settings file, the comments around the import lines point out more details to pay attention to. There is a template `setup_templates/localsettings_template.py` that should be updated whenever a new setting is added to `localsettings.py`.

New features are developped on specific feature branches and merged via a pull request. Relating the Pull Request to an issue is tedious since those are kept in the main repository, just use consistent naming to avoid confusion. It is recommended to use the `Squash and Merge` option when merging pull requests, as long as the feature doesn't involve too many independent parts.

The unittests have been neglected for a while now and are neither guaranteed to work properly nor guarantee any meaningful code coverage (someone should take a look at that some day).
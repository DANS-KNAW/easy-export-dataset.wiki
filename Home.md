The command `easy-export-dataset` is intended to duplicate datasets between fedora instances for testing purposes.

# export-import cycle

A typical session:

    easy-export-dataset easy-dataset:NN sdoNN
    easy-ingest sdoNN
    easy-update-solr-index -i easy-dataset:MM
    easy-update-fs-rdb easy-dataset:MM

Each command has a `--help` option, more info is available in the readme documents that accompany the code on their github home pages. 

- The file `/opt/easy-export-dataset/cfg/application.properties` configures the default source repository, the help info shows how to overrule these defaults.
- Replace `NN` with the proper value of the desired dataset. `sdoNN` is the name of a directory that should not exist, choose a name that suites you.
- The value to use for `MM` is logged by the ingest command.
- The export command logs warnings with user-ids. These ids may not exist in the receiving repository. Either hack these values by replacing them with a ids in the receiving repository or create users with these ids. Mind the roles of these users.



The command `easy-export-dataset` is intended to duplicate EASY datasets between fedora instances for testing purposes.

The export-import cycle
=======================

A typical session:

    easy-export-dataset easy-dataset:NN sdoNN
    easy-ingest sdoNN
    easy-update-solr-index -i easy-dataset:MM
    easy-update-fs-rdb easy-dataset:MM

Each command has a `--help` option, the same information and more is available in the readme documents that accompany the code on their github home pages. 

- The installed file `/opt/easy-export-dataset/cfg/application.properties` configures the default source repository, the help info shows how to overrule these defaults on the command line.
- Replace `NN` with the value of the desired dataset. `sdoNN` is the name of a directory that should not exist, choose a name that suites you.
- The value to use for `MM` is logged by the ingest command.
- update-solr makes the new dataset appear in search results, update-fs-rdb makes the files visible.

The export command logs warnings with user-ids. These ids may not exist in the receiving repository. Either hack these values by replacing them with ids in the receiving repository or create users with these ids. Some of these user ids may be logged at the start of the export that rolled off your screen. You can retrieve them from the daily log file. Note that this log file also includes results from previous sessions on the same day, in that case your might want to drop the filters (sed strips the timestamps, with timestamps sort and uniq make no sense) from the following command:

    grep 'fo.xml contains' /var/log/easy-export-dataset/easy-export-dataset.log \
        | sed 's/.* - //' | sort | uniq

An imaginary example of the filtered log illustrates the roles of the users in the downloaded dataset:

      fo.xml contains depositorId: DEPOSITOR
      fo.xml contains doneById: ARCHIVIST
      fo.xml contains property ownerId:
      fo.xml contains property ownerId: DEPOSITOR
      fo.xml contains requesterId: POTENTIALDOWNLOADER
      fo.xml contains user-id: DOWNLOADER
      fo.xml contains user-id: OTHERDDOWNLOADER

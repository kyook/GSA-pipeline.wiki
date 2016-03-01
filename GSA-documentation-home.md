Welcome to the GSA-pipeline wiki!

Original documentation is here:  http://wiki.wormbase.org/index.php/Caltech_documentation


***


James leaving documentation:
> The following cron jobs on textpresso-dev.caltech.edu automate the GSA pipeline, show location of scripts and demonstrate the order in which they are run.
>
> # GSA WB
> # Step 1 - download entities
> 05    06      *       *       *       cd /home/arunr/gsa/worm/scripts; ./01downloadModEntities.pl 2>/dev/null >/dev/null;
> # Step 2: form sorted lexicon
> 20    20      *       *       2,4,6   cd /home/arunr/gsa/worm/scripts; ./02formSortedLexicon.pl 2>/dev/null >/dev/null;
> # Step 3: linking script periodically checks for new XML files and runs, if any new files
> 12,27,43,57   *       *       *       *       cd /home/arunr/gsa/worm/scripts; ./03link.pl ../incoming_xml/ ../html/ 2>/dev/null >/dev/null;
> # this is the script that checks if Karen wants to re-run the linking script after adding new entities via the journal first pass form.
> 13,28,43,58   *       *       *       *       cd /home/arunr/gsa/worm/scripts; ./06rerunLinking.pl 2>/dev/null >/dev/null;
> # Step 4: this is the script that FTPs the linked XML file after the curator says everything is done
> 06,21,36,51
> # GSA - SGD
> # Step 1 - download entities
> 00    07      *       *       0       cd /home/arunr/gsa/yeast/scripts/; ./01downloadModEntities.pl 2>/dev/null >/dev/null;
> # Step 2 - form sorted lexicon
> 10    07      *       *       0       cd /home/arunr/gsa/yeast/scripts/; ./02formSortedLexicon.pl 2>/dev/null >/dev/null;
> # Step 3: linking script periodically checks for new XML files and runs, if any new files
> 01,16,31,46   *       *       *       *       cd /home/arunr/gsa/yeast/scripts; ./03link.pl ../incoming_xml/ ../html/ 2>/dev/null >/dev/null;
> # Step 4: this is the script that FTPs the linked XML file after the curator says everything is done
> 09,29,49      *       *       *       *       cd /home/arunr/gsa/yeast/scripts; ./07run04and05.pl 2>/dev/null >/dev/null;
> 25    15      *       *       *       cd /home/arunr/gsa/worm/scripts; ./01create_elegans_gene_list.pl 2>/dev/null >/dev/null;
> 27    15      *       *       *       cd /home/arunr/gsa/worm/scripts; ./02create_elegans_variation_list.pl 2>/dev/null >/dev/null;
> 31    17      *       *       *       cd /home/arunr/gsa/worm/scripts; ./03create_elegans_transgene_list.pl 2>/dev/null >/dev/null;
> # GSA - flybase
> # Step 1 - download entities
> 00    08      *       *       0       cd /home/arunr/gsa/fly/scripts/; ./01downloadModEntities.pl 2>/dev/null >/dev/null;
> # Step 2 - form sorted lexicon
> 10    09      *       *       0       cd /home/arunr/gsa/fly/scripts/; ./02formSortedLexicon.pl 2>/dev/null >/dev/null;
> # Step 3: linking script periodically checks for new XML files and runs, if any new files
> 02,17,32,47   *       *       *       *       cd /home/arunr/gsa/fly/scripts; ./03link.pl ../incoming_xml/ ../html/ 2>/dev/null >/dev/null;
> # Step 4: this is the script that FTPs the linked XML file after the curator says everything is done
> 01,21,41
> # Transgene curation - Wen, Karen
> 15    01      *       *       *       cd /data1/Users/arunr/Curator_related/transgene/; ./01ocrPapers.pl 2>/dev/null >/dev/null;
> 30    01      *       *       *       cd /data1/Users/arunr/Curator_related/transgene/; ./02transgenes.pl 2>/dev/null >/dev/null;
> 45    01      15      *       *       cd /data1/Users/arunr/Curator_related/transgene/; ./transgenes_summary.pl 2>/dev/null >/dev/null;
>
> One may have to perform the following manually weekly on textpresso-dev.caltech.edu using the password for citace:
>
> $ cd /home/arunr/gsa/worm/scripts
> $ ./01downloadModEntities.pl
>
> Occasionally, a file could get caught in the pipeline.  The XML may have to be edited if it is the cause (an email will give you a response of which line is causing a problem.).  One would have to edit the latest XML file in:
>   /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/incoming_xml where <MOD> is fly, worm or yeast.
>
> One may have to delete the corresponding file containing the document number in /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/done, /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/logs/, /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/html, /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/entity_link_tables/, /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/first_pass_logs/,
> /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/first_pass_entity_link_tables
>
> and then run the script manually by:
> $ cd /home/arunr/gsa/<MOD>/scripts/
> $ ./03link.pl ../incoming_xml/<docid>.xml ../html
>
> Sometimes files (/data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/linked_xml/<docid>.XML) need to be manually FTP-ed to DJS, ftp1.dartmouthjournals.com.  Ask curator for username and password (not to be written in documentation for security reasons).
>
> There are emails that need to be added (or removed) when GSA people are hired (or leave).  The files with the email addresses are located in:
> /data2/srv/textpresso-dev.caltech.edu/www/docroot/gsa/<MOD>/emails/
>
> where <docid> is the document ID and <MOD> is fly, worm or yeast.
>
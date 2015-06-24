# Project Overview

The Community-enRiched Open WordNet (**CROWN**) project is new semantic network and ontology built on top of [WordNet](http://wordnet.princeton.edu/wordnet/), one of the largest and most-used ontologies available for English.  CROWN extends WordNet by adding new terms and definitions collected from other sources, such as Wiktionary.  Importantly, CROWN is _completely compatible_ with all WordNet tools and software libraries --ever the official WordNet tools-- so you can seamlessly integrate CROWN into your existing applications and workflows with minimal changes.

## Motivation

CROWN was born of the observation that while WordNet was curated for high coverage for many commonly-used English terms, it is often omits many words in the long-tail, such as slang, archaic forms, domain-specific terms, or neologisms.  For example, words such as the following aren't present in WordNet, despite their recognizability:
  * _from the Web:_ e-learning, helpline, mp3, unsubscribe 
  * _from Twitter:_ selfie, retweet, hella, bday, homie 
  * _from Wikipedia:_ admin, verifiability, bio, sockpuppetry, same-sex

Because the core WordNet dictionary is not regularly updated, the CROWN project was launched to extend and enrich the high-quality content already present in WordNet with new content from the long tail.   However, we do highlight the [WordNet stand-off files page](http://wordnet.princeton.edu/wordnet/download/standoff/), which contains several more-recent extensions and related resources to the core WordNet dictionary.

## Objectives

CROWN is intended foremost as a an easy-to-use semantic resource for the community and a resource that is continuously updated and improved.  The core objectives of the project are
  * to allow binary-compatible integration with WordNet libraries -- CROWN should just work.™
  * to integrate data from a wide-variety of sources and domains -- CROWN fills the knowledge gaps to support semantic applications on all types of text.
  * to provide opportunities for community collaboration and improvement -- CROWN is an open research platform where other researchers are encouraged to develop new methods for taxonomy enrichment.
  
To meet these objectives, the CROWN build process was created.  The build is an automatic procedure that processes definitional text and ultimately produce WordNet-compatible dictionaries.  Because the process is automatic, CROWN is expected to be slightly noisy in how some new terms and sense are integrated into WordNet.  However, the trade-off is made for more precise enrichment, rather than simply including all new terms.  As CROWN develops, we intend that newer versions of its dictionaries will have reduced noise as well as additional coverage.

## Getting CROWN

Check out our [Releases](https://github.com/davidjurgens/crown/wiki/Releases) page for full details on all the available versions of CROWN, or go directly to our [download site](http://cs.mcgill.ca/~jurgens/crown/) to get the data.

## Citing

If you use CROWN in an academic work, we ask that you please include the following reference:

     @inproceedings{jurgens2015reserating,
      title={Reserating the awesometastic: An automatic extension of the WordNet taxonomy for novel terms},
      author={Jurgens, David and Pilehvar, Mohammad Taher},
      year={2015},
      booktitle={Proceedings of the 2015 Conference of the North American Chapter of the Association for Computational Linguistics – Human Language Technologies (NAACL HLT 2015)},
      location={Denver, Colorado},
    }


## License

The Wiktionary portion of the CROWN data is licensed under [Creative Commons Attribution Share-Alike 3.0](https://creativecommons.org/licenses/by-sa/3.0/) and the WordNet data is licensed under the [WordNet License](http://wordnet.princeton.edu/wordnet/license/).  Both licenses allow for full integration of the data into commercial products with their respective requirements for attribution.  

The software responsible for building CROWN is licensed under [Attribution-NonCommercial-ShareAlike 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0).  For terms for using of the build software commercially, please contact the maintainers.

## Contact

For general questions or discussion, please get in touch with us on our [Google
group page](https://groups.google.com/d/forum/crown-users) or by email at `crown-users@googlegroups.com`.

If you have discovered a bug in the build software or want to report an error in
the CROWN data, please create a new
[Issue](https://github.com/davidjurgens/crown/issues) on our github page.

## The Team

CROWN was conceived of through a joint effort by [David Jurgens](http://cs.mcgill.ca/~jurgens) and [Mohammad Taher Pilehvar](http://www.pilevar.com/taher/).  The two recognized a clear need for additional lexica in WordNet and with a blaze of hacking put together the first version of CROWN, which was published in the Proceedings of the Annual Meeting of the  North American chapter of the Association for Computational Linguistics (NAACL).

Crown is intended as a _community_ resource and we highly welcome new contributors.  Even bug reports and bad-synset-attachment reports are very welcomed as they help us improve the resource.  We hope the list of team members will grow in the future!

## Version History
* 2.0 - _In Progress_
  * Highlights:
    * Complete overhaul of code base to use Maven
    * Now includes support for going straight from Wiktionary dump to CROWN build
    * Support for more WordNet relation types: Meronymy and Domain-links
    * More extensibility for extracting relations from glosses
    * Pluggable framework for adding new data sources in the future

* 1.0 - April 21, 2015
  * Highlights:
    * First working copy of CROWN
    * Support for WordNet hypernymy and antonymy relations

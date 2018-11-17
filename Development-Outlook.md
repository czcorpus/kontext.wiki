* [Overall appearance](#overall_appearance)
* [Query construction](#query_construction)
* [User corpora and subcorpora](#user_corpora_and_subc)
* [Frequency data](#frequency_data)
* [Document view / Reading interface](#document-view--reading-interface)

***


This page briefly describes major features of KonText planned to be implemented in the distant future.

Important notice: the list is tentative and very likely to change.

Please do get in touch with us in case you are thinking about similar functionality.

## Overall appearance <a name="overall_appearance"></a>

### Beginner mode
  * motivation: people new to corpus linguistics may feel confused by the full functionality of KonText, especially considering its planned enhancements
  * current status: expert mode only
  * properties: KonText would have two basic modes of operation: beginner and expert mode; its current appearance will serve as the expert mode, while the beginner mode will have to be created as its simplified version which should be designed with mobile devices in mind

## Query construction <a name="query_construction"></a>

### Intuitive graphical query construction (GQC)
  * motivation: enabling users with limited knowledge of CQL to use more sophisticated queries by means of an intuitive graphical widget (full CQL will not be supported, though)
  * current status: six query types with a significant gap between CQL and all other ones
  * properties: easy switching from GQC to CQL (and if possible also vice versa); a nice feature would be updating the CQL form according to what has been selected in GQC; replacement of the other query types. 

### More general tag builder

  * motivation: to make the tag builder usable on wider range of tagsets, e.g. for the InterCorp or other foreign-language corpora
  * current status: tag builder requires a positional tagset where every combination of character & position is guaranteed to have the same meaning
  * properties: to be discussed, as there is a trade-off between general usability of the tag-builder and work needed both in terms of programming and complex configuration during the deployment; conceptual foundation for InterCorp - mapping between language-specific tagsets and a mediating taxonomy (OLiA, Universal Dependencies) as an optimal strategy

An example of one GQC tool that includes an abstraction of morphology is implemented in [Korp](http://spraakbanken.gu.se/korp/#?corpus=fsbbloggvuxna,magmakolumner,informationstidningar,lagtexter,myndighet,propositioner,barnlitteratur,fsbessaistik,fsbsakprosa,fsbskonlit1960-1999,fsbskonlit2000tal,ungdomslitteratur,fnb1999,fnb2000,hbl1991,hbl1998,hbl1999,hbl20122013,hbl2014,jakobstadstidning1999,jakobstadstidning2000,pargaskungorelser2011,pargaskungorelser2012,sydosterbotten2010,sydosterbotten2011,sydosterbotten2012,sydosterbotten2013,sydosterbotten2014,vasabladet1991,vasabladet2012,vasabladet2013,vasabladet2014,abounderrattelser2012,abounderrattelser2013,osterbottenstidning2011,osterbottenstidning2012,osterbottenstidning2013,osterbottenstidning2014,borgabladet,vastranyland,at2012,ostranyland,astra1960-1979,astranova,bullen,fanbararen,finsktidskrift,forumfeot,hankeiten,hanken,jft,kallan,meddelanden,nyaargus,studentbladet,svenskbygden,romi,romii,rom99,storsuc,bloggmix1998,bloggmix1999,bloggmix2000,bloggmix2001,bloggmix2002,bloggmix2003,bloggmix2004,bloggmix2005,bloggmix2006,bloggmix2007,bloggmix2008,bloggmix2009,bloggmix2010,bloggmix2011,bloggmix2012,bloggmix2013,bloggmix2014,bloggmixodat,twitter,gp1994,gp2001,gp2002,gp2003,gp2004,gp2005,gp2006,gp2007,gp2008,gp2009,gp2010,gp2011,gp2012,gp2013,gp2d,press65,press76,press95,press96,press97,press98,webbnyheter2001,webbnyheter2002,webbnyheter2003,webbnyheter2004,webbnyheter2005,webbnyheter2006,webbnyheter2007,webbnyheter2008,webbnyheter2009,webbnyheter2010,webbnyheter2011,webbnyheter2012,webbnyheter2013,attasidor,dn1987,ordat,fof,snp7879,suc3,sfs,wikipedia-sv,talbanken&cqp=%5Bpos%20!%3D%20%22JJ%22%20%26%20pos%20%3D%20%22JJ%22%5D&search_tab=1&lang=en): 
  - a nice thing is that it keeps the abstracted view, unlike our current tag builder, that leaves the user with the textual tag only (string with maybe some regex), once the tag is constructed. 
  - A not so nice thing is that it doesn't filter possible choices dynamically like the current Kontext tag builder, or Dan's [Interset tag builder](http://quest.ms.mff.cuni.cz/cgi-bin/interset/index.pl)

## User corpora and subcorpora <a name="user_corpora_and_subc"></a>

### General mechanism for creation and management of (sub)corpora
  * motivation: user requests as well as easy administration of available (sub)corpora
  * current status: no such mechanism, only users can create their own subcorpora that cannot be shared; storing the within condition already implemented, but not used so far
  * properties: this feature would make use of the within condition that created the particular subcorpus; the within condition would be editable and also shareable among users

### Creation of user corpora
  * description: to enable users to create their own (possibly lemmatized and tagged) corpora
  * current status: no such functionality
  * dependencies: corpus sharing required for maximum usability
  
### Subcorpus blending module :heavy_check_mark:  
  * description: selection of documents not only according to the given constraints, but also user-selected ratios (e.g. newspaper subcorpus that would contain 30 % title_A, 30 % title_B, 30 % title_C and 10 % other newspapers)
  * current status: no such functionality
  * properties: given the set of constraints and ratios, the module would select a suitable subset of documents (this is a computationally demanding task, but sufficient solution can presumably be found in real time)
  * dependencies: corpus sharing required for maximum usability

## Frequency data <a name="frequency_data"></a>

### Statistical module
  * motivation: helping users with limited statistical background to make valid judgements
  * current status: being implemented in the CNC
  * properties: comparison of two frequencies in the same corpus/between two corpora; lexical richness; statistical confidence based on random samples

### Multidimensional frequency distribution with visualisation :heavy_check_mark:
  * motivation: enabling two-(or more-)dimensional frequency distributions, e.g. for a combination of txtype and publication year OR education and genre
  * current status: one-dimensional frequency distributions only
  * properties: structural attributes only; attractive visualisations; related with statistical module (contingency tables, correlations); possibly n dimensions; inspiration e.g. [here](http://webpivottable.com/)
  * notice: Manatee API seems to provide basic support, but this is definitely worth checking

### Advanced collocational module(s)
  * motivation: providing an alternative to the Word Sketches
  * current status: only regular collocation lists available
  * properties: based on cooccurrence profiles (Belica) and/or p-collocations (Cvrček); another option would be to make use of syntactic relations (if available)
  * We can start small, like [in Korp][1]. Their Word Picture is not quite the full Sketch, but still useful. 


[1]: https://spraakbanken.gu.se/korp/#?lang=en&stats_reduce=word&cqp=%5B%5D&corpus=fsbbloggvuxna,magmakolumner,informationstidningar,lagtexter,myndighet,propositioner,barnlitteratur,fsbessaistik,fsbsakprosa,fsbskonlit1960-1999,fsbskonlit2000tal,ungdomslitteratur,fnb1999,fnb2000,hbl1991,hbl1998,hbl1999,hbl20122013,hbl2014,jakobstadstidning1999,jakobstadstidning2000,pargaskungorelser2011,pargaskungorelser2012,sydosterbotten2010,sydosterbotten2011,sydosterbotten2012,sydosterbotten2013,sydosterbotten2014,vasabladet1991,vasabladet2012,vasabladet2013,vasabladet2014,abounderrattelser2012,abounderrattelser2013,osterbottenstidning2011,osterbottenstidning2012,osterbottenstidning2013,osterbottenstidning2014,borgabladet,vastranyland,at2012,ostranyland,astra1960-1979,astranova,bullen,fanbararen,finsktidskrift,forumfeot,hankeiten,hanken,jft,kallan,meddelanden,nyaargus,studentbladet,svenskbygden,romi,romii,rom99,storsuc,bloggmix1998,bloggmix1999,bloggmix2000,bloggmix2001,bloggmix2002,bloggmix2003,bloggmix2004,bloggmix2005,bloggmix2006,bloggmix2007,bloggmix2008,bloggmix2009,bloggmix2010,bloggmix2011,bloggmix2012,bloggmix2013,bloggmix2014,bloggmix2015,bloggmixodat,twitter,gp1994,gp2001,gp2002,gp2003,gp2004,gp2005,gp2006,gp2007,gp2008,gp2009,gp2010,gp2011,gp2012,gp2013,gp2d,press65,press76,press95,press96,press97,press98,webbnyheter2001,webbnyheter2002,webbnyheter2003,webbnyheter2004,webbnyheter2005,webbnyheter2006,webbnyheter2007,webbnyheter2008,webbnyheter2009,webbnyheter2010,webbnyheter2011,webbnyheter2012,webbnyheter2013,attasidor,dn1987,ordat,fof,sfs,snp7879,suc3,wikipedia-sv,talbanken&search=lemgram%7Ci_första_hand..abm.1&word_pic&show_map&result_tab=3

## Document view / Reading interface
  * Motivation: Many use cases, especially outside linguistics, need to read and study the whole document
  * current status: there is the `token detail` whose context size can be set. There is also `doc.source` attribute that can point to the original document. 
  * properties: This is a complex problem, potentially we can create even a separate "close reading" application. But as a first step we could allow to configure visualisation of `<doc>` attributes either in the concordance or token detail view and go from there. 

### 1) Linking to corpora that have their web presentations
E.g. if we create a parliamentary corpus from [Czech Parliament data](http://www.psp.cz/eknih/index.htm), or for corpus search over existing digital libraries in Kramerius like http://www.digitalniknihovna.cz/. 
  - a document title displayed in the token detail that would also serve as a link
  - document attributes might show better formatted and next to the `doc id`
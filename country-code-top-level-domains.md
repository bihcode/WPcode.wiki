{{For|the full list of country code top-level domains|List of Internet top-level domains}}

A '''country code top-level domain''' ('''ccTLD''') is an [[Internet]] [[top-level domain]] generally used or reserved for a [[country]], sovereign state, or [[dependent territory]] identified with a [[country code]].

All [[ASCII]] ccTLD identifiers are two letters long, and all two-letter top-level domains are ccTLDs. In 2010, the [[Internet Assigned Numbers Authority]] (IANA) began implementing [[internationalized country code top-level domain]]s, consisting of language-native characters when displayed in an end-user application. Creation and delegation of ccTLDs is described in RFC 1591, corresponding to [[ISO 3166-1]] [[ISO 3166-1 alpha-2|alpha-2]] [[country codes]].

==Types==
{{main|Top-level domain#Types}}

As of 2015, IANA distinguishes the following groups of top-level domains:<ref>{{cite web|url=https://www.iana.org/domains/root/db/ |title=IANA root zone database |publisher=Iana.org |date= |accessdate=2015-11-10}}</ref>

*[[.arpa|infrastructure top-level domain]] (ARPA)
*[[generic top-level domain]]s (gTLD)
*[[generic top-level domain|restricted generic top-level domains]] (grTLD)
*[[sponsored top-level domain]]s (sTLD)
*[[country code top-level domain]]s (ccTLD)
*[[.test|test top-level domains]] (tTLD)

==Delegation and management==
IANA is responsible for determining an appropriate trustee for each ccTLD. Administration and control is then delegated to that trustee, which is responsible for the policies and operation of the domain. The current delegation can be determined from [http://www.iana.org/cctld/cctld-whois.htm IANA's list of ccTLDs]. Individual ccTLDs may have varying requirements and fees for registering [[subdomains]]. There may be a local presence requirement (for instance, citizenship or other connection to the ccTLD), as for example the [[Canada|Canadian]] ([[.ca|ca]]) and [[Germany|German]] ([[.de|de]]) domains, or registration may be open.

==History==
The first registered ccTLD were [[.us]], [[.uk]], and [[.il]], all registered in 1985. In 1986, [[.au]], [[.de]], [[.fi]], [[.fr]], [[.jp]], [[.kr]], [[.nl]] and [[.se]] were registered.

==Relation to ISO 3166-1==
{{quote|The IANA is not in the business of deciding what is and what is not a country. The selection of the ISO 3166 list as a basis for country code top-level domain names was made with the knowledge that ISO has a procedure for determining which entities should be and should not be on that list.|[[Jon Postel]]|RFC 1591<ref>{{cite web |url=http://tools.ietf.org/html/rfc1591#section-4 |title=RFC 1591 - Domain Name System Structure and Delegation |date=March 1994 |author=[[Jon Postel]] |accessdate=2008-06-22 }}</ref>}}

===Unused ISO 3166-1 codes===
Almost all current ISO 3166-1 codes have been assigned and do exist in DNS.
However, some of these are effectively unused. In particular, the ccTLDs for the Norwegian dependency [[Bouvet Island]] (<tt>[[.bv|bv]]</tt>) and the designation [[Svalbard and Jan Mayen]] (<tt>[[.sj|sj]]</tt>) do exist in DNS, but no subdomains have been assigned, and it is [[Norid]] policy not to assign any at present. Two [[France|French]] territories, <tt>[[.bl|bl]]</tt> ([[Saint Barthélemy]]) and <tt>[[.mf|mf]]</tt> ([[Saint Martin (France)|Saint Martin]]), {{As of|2008|alt=still}} await local assignment by France's government.

The code <tt>[[.eh|eh]]</tt>, although eligible as ccTLD for [[Western Sahara]], has never been assigned and does not exist in [[Domain Name System|DNS]]. Only one subdomain is still registered in <tt>[[.gb|gb]]</tt><ref>{{cite web|url=http://dnstools.ws/tools/lookup.php?host=dra.hmg.gb&type=ANY|title=DNS loookup for dra.hmg.gb|year=2010|accessdate=2010-07-03}}</ref>{{Failed verification|talk=dra.hmg.gb|date=July 2013}} (ISO 3166-1 for the [[United Kingdom]]) and no new registrations are being accepted for it. Sites in the United Kingdom generally use <tt>[[.uk|uk]]</tt> (see below).

The former [[.um]] ccTLD for the [[United States Minor Outlying Islands|U.S. Minor Outlying Islands]] was removed in April 2008. Under RFC 1591 rules [[.um]] is eligible as a ccTLD on request by the relevant governmental agency and local Internet user community.

===ASCII ccTLDs not in ISO 3166-1===
Several ASCII ccTLDs are in use that are not ISO 3166-1 two-letter codes. Some of these codes were specified in older versions of the ISO list.
* <tt>[[.uk|uk]]</tt> ([[United Kingdom]]): The ISO 3166-1 code for the United Kingdom is GB.  However, the [[JANET]] network had already selected <tt>uk</tt> as a top-level identifier for its pre-existing [[JANET NRS|Name Registration Scheme]], and this was incorporated into the DNS root. <tt>[[.gb|gb]]</tt> was assigned with the intention of a transition, but this never occurred and the use of <tt>uk</tt> is now entrenched.
* <tt>[[.su|su]]</tt> This obsolete ISO 3166 code for the [[Soviet Union]] was assigned when the Soviet Union was still extant; moreover, new <tt>su</tt> registrations are accepted.
* <tt>[[.ac|ac]]</tt> ([[Ascension Island]]): This code is a vestige of [[Internet Assigned Numbers Authority|IANA's]] decision in 1996 to allow the use of codes reserved in the [[ISO 3166-1 alpha-2]] reserve list for use by the [[Universal Postal Union]]. The decision was later reversed, with Ascension Island now the sole outlier. (Three other ccTLDs, <tt>[[.gg|gg]]</tt> ([[Guernsey]]), <tt>[[.im|im]]</tt> ([[Isle of Man]]) and <tt>[[.je|je]]</tt> ([[Jersey]]) also fell under this category from 1996 until they received corresponding ISO 3166 codes in March 2006.)
* <tt>[[.eu|eu]]</tt> ([[European Union]]): On September 25, 2000, [[ICANN]] decided to allow the use of any two-letter code in the [[ISO 3166-1]] reserve list that is reserved for all purposes. Only EU currently meets this criterion. Following a decision by the EU's Council of Telecommunications Ministers in March 2002, progress was slow, but a [[domain name registry|registry]] (named [[EURid]]) was chosen by the [[European Commission]], and criteria for allocation set: [[ICANN]] approved <tt>[[.eu|eu]]</tt> as a ccTLD, and it opened for registration on 7 December 2005 for the holders of prior rights. Since 7 April 2006, registration is open to all.

===Historical ccTLDs===
There are three ccTLDs that have been deleted after the corresponding 2-letter code was withdrawn from ISO 3166-1: <tt>[[.cs|cs]]</tt> (for [[Czechoslovakia]]), <tt>[[.zr|zr]]</tt> (for [[Zaire]]) and <tt>[[.tp|tp]]</tt> (for [[East Timor]]). There may be a significant delay between withdrawal from ISO 3166-1 and deletion from the DNS; for example, ZR ceased to be an ISO 3166-1 code in 1997, but the <tt>zr</tt> ccTLD was not deleted until 2001. Other ccTLDs corresponding to obsolete ISO 3166-1 codes have not yet been deleted. In some cases they may never be deleted due to the amount of disruption this would cause for a heavily used ccTLD. In particular, the Soviet Union's ccTLD <tt>[[.su|su]]</tt> remains in use more than twenty years after SU was removed from ISO 3166-1.

The historical country codes <tt>[[.dd|dd]]</tt> for the [[German Democratic Republic]] and <tt>yd</tt> for [[South Yemen]] were eligible for a ccTLD, but not allocated; see also <tt>[[.de|de]]</tt> and <tt>[[.ye|ye]]</tt>.

The temporary reassignment of country code <tt>cs</tt> ([[Serbia and Montenegro]]) until its split into <tt>[[.rs|rs]]</tt> and <tt>[[.me|me]]</tt> ([[Serbia]] and [[Montenegro]], respectively) led to some controversies<ref>{{cite web
|url=http://www.iab.org/documents/correspondence/2003-09-25-icann-cs-code.html
|title=IAB input related to the .cs code in ISO 3166
|date=2003-09-24
|author=Leslie Daigle
|publisher=[[Internet Architecture Board|IAB]]
|accessdate=2008-06-22 }}</ref><ref>{{cite web
|url=http://www.iab.org/documents/correspondence/2003-09-25-iso-cs-code.html
|title=IAB comment on stability of ISO 3166 and other infrastructure standards
|date=2003-09-24
|author=Leslie Daigle
|publisher=[[Internet Architecture Board|IAB]]
|accessdate=2008-06-22 }}</ref> about the stability of ISO 3166-1 country codes, resulting in a second edition of ISO 3166-1 in 2007 with a guarantee that retired codes will not be reassigned for at least 50 years, and the replacement of RFC 3066 by RFC 4646 for country codes used in [[language tag]]s in 2006.

The previous ISO 3166-1 code for [[Yugoslavia]], YU, was removed by ISO on 2003-07-23, but the <tt>[[.yu|yu]]</tt> ccTLD remained in operation. Finally, after a two-year transition to Serbian <tt>[[.rs|rs]]</tt> and Montenegrin <tt>[[.me|me]]</tt>, the .yu domain was phased out in March 2010.

Australia was originally assigned the <tt>[[.au#Historic second-level domains|oz]]</tt> country code, which was later changed to <tt>[[.au|au]]</tt> with the <tt>.oz</tt> domains moved to <tt>.oz.au</tt>.

==Internationalized ccTLDs==
An [[internationalized country code top-level domain]] (IDN ccTLD) is a top-level domain with a specially encoded domain name that is displayed in an end user application, such as a [[web browser]], in its language-native script or [[alphabet]], such as the [[Arabic alphabet]], or a non-alphabetic [[writing system]], such as [[Chinese character]]s. IDN ccTLDs are an application of the [[internationalized domain name]] (IDN) system to top-level Internet domains assigned to countries, or independent geographic regions.

ICANN started to accept applications for IDN ccTLDs in November 2009,<ref>{{cite press release|title=ICANN Bringing the Languages of the World to the Global Internet|url=http://www.icann.org/en/announcements/announcement-30oct09-en.htm|date=30 October 2009|publisher=Internet Corporation For Assigned Names and Numbers (ICANN)|accessdate=30 October 2009}}</ref> and installed the first set into the Domain Names System in May 2010. The first set was a group of Arabic names for the countries of Egypt, Saudi Arabia, and the United Arab Emirates. By May 2010, 21 countries had submitted applications to ICANN, representing 11 languages.<ref>{{cite news
|title='Historic' day as first non-Latin web addresses go live
|publisher=BBC News|date=May 6, 2010
|url=http://news.bbc.co.uk/2/hi/technology/10100108.stm
|accessdate=2010-05-07
}}</ref>

ICANN requires all potential international TLDs to use at least one letter that does not resemble a Latin letter, or have at least three letters, in an effort to avoid [[IDN homograph attack]]s. Nor shall the international domain name look like another domain name, even if they have different alphabets. Between Cyrillic and Greek alphabets, for example, this could happen.

==Unconventional usage==
{{Main|Vanity URL}}
{{refimprove section|date=March 2011}}
Lenient registration restrictions on certain ccTLDs have resulted in various [[domain hack]]s. Domain names such as <tt>I.am</tt>, <tt>tip.it</tt>, <tt>start.at</tt> and <tt>go.to</tt> form well-known English phrases, whereas others combine the [[second-level domain]] and ccTLD to form one word or one title, creating domains such as <tt>[[blo.gs]]</tt> of [[South Georgia and the South Sandwich Islands]] (<tt>[[.gs|gs]]</tt>), <tt>youtu.be</tt> of [[Belgium]] (<tt>[[.be|be]]</tt>), <tt>[[Delicious (website)|del.icio.us]]</tt> of the [[United States]] (<tt>[[.us|us]]</tt>), and <tt>[[cr.yp.to]]</tt> of [[Tonga]] (<tt>[[.to|to]]</tt>).  The <tt>.co</tt> domain of Colombia has been cited since 2010 as a potential competitor to generic TLDs for commercial use, because it may be an abbreviation for ''company''.<ref name="unique">{{cite web |url=http://www.cointernet.co/frequently-asked-questions/general-co-faqs#q5 |title=General .CO FAQs: What makes .CO such a unique opportunity? |work=[http://cointernet.co cointernet.co] |accessdate=2013-07-20 |publisher=.CO Internet S.A.S. |location=Colombia }}</ref>

Some ccTLDs may also be used for [[typosquatting]]. The domain ''cm'' of [[Cameroon]] has generated interest due to the possibility that people might miss typing the letter ''o'' for sites in the ''com''.<ref>{{cite news
|title=The man who owns the Internet
|publisher=CNN Money|date=2007-06-01
|url=http://money.cnn.com/magazines/business2/business2_archive/2007/06/01/100050989/index.htm
|accessdate=2010-11-05
}}</ref>

===Commercial usage===
Some of the world's smallest countries and non-sovereign or colonial entities with their own country codes have opened their TLDs for worldwide commercial use, some of them free like [[.tk]].

==See also==
* [[List of Internet top-level domains#Country code top-level domains|List of ccTLDs]]
* [[Country code top-level domains with commercial licenses]]
* [[gccTLD]]

==Notes and references==
{{Reflist|2}}

==External links==
Related websites
* [http://www.iana.org/domains/root/db/ IANA's list of TLDs] – official site
* [http://www.wipo.int/amc/en/domains/cctld/index.html World Intellectual Property Organization] ([[WIPO]]) [[Domain name]] dispute resolution
* [http://www.wwtld.org/ World-Wide Alliance of Top Level Domain-names]
* [http://www.norid.no/domenenavnbaser/domreg.html Norid: Domain name registries around the world]
* [http://www.robert.net/ccTLD/ ccTLD and TLD analysis of several Zone files]
* [http://ccnso.icann.org/ The ICANN Country Code Names Supporting Organisation (ccNSO)]

{{Clear}}
{{ccTLD}}
{{Geocoding-systems}}

{{DEFAULTSORT:Country Code Top-Level Domain}}

[[Category:Top-level domains]]
[[Category:Country codes]]
[[Category:Domain name system]]
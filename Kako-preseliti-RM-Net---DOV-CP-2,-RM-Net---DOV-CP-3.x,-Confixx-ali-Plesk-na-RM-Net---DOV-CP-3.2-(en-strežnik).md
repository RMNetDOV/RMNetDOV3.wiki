V tem navodilu bomo pokazali, kako uporabiti orodje za selitev RM Net - DOV CP 2.0 za selitev enega strežnika na nov strežnik RM Net - DOV CP 3.2. Orodje za selitev je del kompleta orodij RM Net - DOV CP za selitev, ki je [na voljo tukaj](https://www.ispconfig.org/add-ons/ispconfig-migration-tool/).

### Orodje za selitev RM Net - DOV CP lahko uporabite za selitev teh nadzornih plošč gostovanja na strežnik RM Net - DOV CP 3.2:

* RM Net - DOV CP 2
* RM Net - DOV CP 3 in 3,1
* Plesk 10 - 12.5
* Plesk Onyx
* Confixx
* Cpanel

V tej vadnici bomo preselili strežnik RM Net - DOV CP 3.0 v nov sistem, ki izvaja RM Net - DOV CP 3.2. Selitev z drugih podprtih nadzornih plošč gostovanja poteka podobno. Orodje za selitev vas bo korak za korakom vodilo skozi postopek selitve.

## Predpogoji

* RM Net - DOV CP 3.x na izvornem strežniku.
* RM Net - DOV CP 3.1.7 ali novejši na ciljnem strežniku.
* PHP 5.3+ s podporo za JSON, mcrypt, OpenSSL in mbstring na viru.
* Stari in novi strežnik ne smeta biti povezana z istim glavnim strežnikom. Če so povezani z istim masterjem, namesto tega uporabite RMNetDOVCopy (ki je 
  prav tako del kompleta selitvenih orodij).
* [Licenca orodja za selitev](https://www.ispconfig.org/add-ons/ispconfig-migration-tool/) .
* Stari in novi strežnik morata uporabljati istega odjemalca Let's Encrypt. Če vaš stari strežnik uporablja certbot, se prepričajte, da tudi novi sistem 
  uporablja certbot in ne acme.sh.


https://www.howtoforge.com/tutorial/how-to-migrate-ispconfig-confixx-plesk-to-ispconfig-31-single-server/
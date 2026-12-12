# Soukromí a data

Aktualizováno: 6. prosince 2026. AvoCook neobsahuje žádné reklamní ani analytické nástroje. Některé funkce využívají síťové služby, jak je popsáno níže.

## Moje kuchyně, hlas a místní připomínky

Jídelní plány, zásoby, data, osobní hodnocení, poznámky, dietní označení, menu a historie vaření se ukládají místně, odděleně pro každý účet receptů. Tyto soukromé poznámky se nezahrnují do publikování v komunitě ani do PDF kuchařek. Úplná záloha Moje kuchyně obsahuje tyto informace i recepty; běžná záloha receptů data Moje kuchyně neobsahuje.

Volitelné příkazy při vaření vyžadují oprávnění k mikrofonu a rozpoznávání řeči. Rozpoznávání probíhá pouze v podporovaném rozpoznávači přímo v zařízení; síťová záložní varianta neexistuje. AvoCook neukládá zvuk ani přepisy. Poslech se zastaví, když se obrazovka vaření zavře nebo aplikace přejde na pozadí.

Automatické zálohy uchovávají až sedm denních kopií vašich receptů a dat Moje kuchyně ve vlastním úložišti aplikace v zařízení; nenahrávají se nikam. Řídí se nastavením zálohování vašeho zařízení. Fotky uložené jen v zařízení jsou do zálohy vloženy; online obrázky zůstávají jako odkazy. Automatické zálohy můžete vypnout v Moje kuchyně > Zálohy.

S účtem Nextcloud ukládá volitelná synchronizace Moje kuchyně jídla, zásoby, poznámky z deníku, menu a stravovací preference do souboru `AvoCook/kitchen.json` ve vašich souborech Nextcloud a vyměňuje je přímo s vaším serverem, stejně jako recepty. Běžící časovače, nastavení připomínek a identifikátory nákupních skupin zůstávají v každém zařízení. Vypnutím synchronizace se zastaví další výměny; soubor na vašem serveru zůstane, dokud ho nesmažete.

Na iPhonu čte widget Dnes krátký souhrn (dnešní jídla, několik potravin k brzkému spotřebování a počet položek, které zbývá koupit) ze sdíleného úložiště App Group aplikace v zařízení. Názvy, popisy a klíčová slova uložených receptů indexuje Spotlight v zařízení, abyste je mohli vyhledávat; index se odstraní, když se odhlásíte. Časovače vaření se mohou zobrazovat jako Live Activities na zamčené obrazovce a v Dynamic Island; spouštějí se místně a nepoužívá se žádná služba push.

Volitelné připomínky zásob se plánují v zařízení. Názvy produktů se mohou podle nastavení systému zobrazit na zamčené obrazovce. Vygenerované suroviny používají vámi zvolený režim nákupů, včetně sdílení nebo synchronizace s Připomínkami (Apple Reminders), pokud jste je zapnuli.

## Recepty, Nextcloud a zálohy

Místní recepty a fotky se ukládají ve vašem zařízení. Jinam se odesílají, když se rozhodnete je synchronizovat, sdílet, exportovat nebo publikovat. S Nextcloud Cookbook nebo Pantry se data vyměňují přímo s vámi zvoleným serverem. Mezipaměti Pantry a průběh migrace se ukládají odděleně pro každý účet Nextcloud; odhlášení automaticky nezkopíruje položky Pantry do místního nákupního seznamu. Se zapnutou synchronizací inventáře Pantry se váš inventář (názvy, množství, data, čárové kódy a umístění) vyměňuje s vámi zvolenými inventáři Pantry a je viditelný pro danou domácnost; nutriční údaje z Open Food Facts zůstávají v zařízení.

Přihlašovací údaje k Nextcloudu a klíče API pro AI se uchovávají v zabezpečeném úložišti operačního systému prostřednictvím Expo SecureStore. Recepty, fotky a běžné předvolby používají SQLite, soubory nebo úložiště aplikace. Interval obnovování receptů se ukládá místně spolu s ostatními předvolbami a nepřenáší se. iOS může zabezpečené úložiště zachovat i po přeinstalaci; data mohou obnovit také zálohy zařízení. Před odinstalací exportujte zálohu receptů.

Výchozí je HTTPS. Výslovně nastavený server HTTP odesílá přihlašovací údaje, recepty a obrázky bez šifrování přenosu. Aplikace na HTTP při připojování upozorní. Exporty receptů mohou obsahovat fotky a osobní údaje: zvažte, kde je sdílíte.

## Komunita Firebase a sdílené nákupní seznamy

AvoCook při spuštění zahájí anonymní relaci ověření Firebase, a to i v místním režimu. Firebase obdrží anonymní identifikátor a síťové informace potřebné ke zpracování připojení. Pro tuto relaci není vyžadována e-mailová adresa ani heslo.

Recepty komunity, jména autorů, profily, hodnocení, nahlášení a sdílené nákupní seznamy využívají Firebase. Publikované recepty vidí ostatní uživatelé. Kdokoli se sdílecím kódem nákupního seznamu se k tomuto seznamu může připojit. Nezahrnujte do publikovaného obsahu soukromé informace. Pravidla přístupu na serveru a nastavení uchovávání dat ve Firebase se spravují odděleně od této aplikace; odhlášení vzdálený obsah nesmaže.

V Nastavení > Účet odstraní akce Smazat moje komunitní data vaše publikované recepty, jejich nahrané fotky, vaši rezervovanou přezdívku a samotný anonymní účet Firebase. Hodnocení a nahlášení, která jste provedli, zůstávají jako anonymní záznamy o moderaci a hodnocení, které již nejsou propojeny s žádnou identitou. Pokud komunitu použijete znovu, vytvoří se nová, nesouvisející anonymní identita. Autoři, které zablokujete, se ukládají pouze ve vašem zařízení a jejich recepty jsou ve vašem zobrazení komunity skryty.

## Import receptů, AI a překlad

Skenování fotky receptu nebo PDF probíhá v zařízení: text přečte operační systém (Apple Vision na iOS, ML Kit na Androidu) a pokud to zařízení nabízí, uspořádá ho jeho vestavěná AI (Apple Intelligence nebo Gemini Nano). Nic se neodesílá, není potřeba žádný účet ani klíč API a fotky se neuchovávají. Koncept se uloží, jen když zvolíte Uložit.

Import z URL stáhne vybranou stránku přímo z jejího webu. Daný web obdrží běžné informace o síťovém požadavku.

Volitelné skenování a generování pomocí AI odesílá vybranou fotku nebo zadaný text poskytovateli API nastavenému v Nastavení, s použitím vašeho klíče API. Přístup k fotoaparátu a fotkám vám také umožňuje přidávat obrázky k receptům místně. Obrázky v receptech, které synchronizujete, sdílíte nebo publikujete, mohou opustit zařízení.

Automatický překlad receptů komunity odesílá text receptu do Google Translate, se službou MyMemory jako záložní variantou. Nepoužívá váš nastavený klíč API pro AI. Dříve načtené recepty komunity a úspěšné překlady se ukládají do mezipaměti v zařízení pro čtení offline. Tito poskytovatelé zpracovávají požadavky podle vlastních podmínek a zásad ochrany soukromí.

Volitelný asistent pro lednici odešle fotku, jen když zvolíte Analyzovat, a poté odešle potvrzený text surovin a viditelná omezení, jen když zvolíte Vytvořit. Fotka se k receptu nepřipojuje ani se neukládá v datech Moje kuchyně. Uložení upravitelného konceptu receptu je samostatná akce a řídí se vaším běžným nastavením ukládání a synchronizace. Váš nastavený poskytovatel může tyto požadavky zpoplatnit.

## Vinný sklep a sommelier

Vaše vína, sklepní kniha, degustace, ceny a doporučená období zrání se ukládají v Moje kuchyně v zařízení a jsou zahrnuta v zálohách Moje kuchyně i ve volitelné synchronizaci Moje kuchyně s vaším Nextcloudem. Fotky etiket a faktur se čtou v zařízení a neuchovávají se. Vyhledávání podle čárového kódu odesílá do Open Food Facts pouze čárový kód. Připomínky ze sklepa jsou místní oznámení.

Volitelný sommelier odesílá krátký souhrn vín, která ve sklepě ještě máte, jídla, na které se ptáte, a vaši otázku poskytovateli AI nastavenému v Nastavení, s vaším klíčem. Naplánovaná jídla, poznámky a ceny se odesílají, jen pokud to povolíte, a přesný text si můžete před odesláním přečíst. U bezplatných tarifů mohou poskytovatelé využívat požadavky ke zlepšování svých modelů.

## Připomínky (Apple Reminders), aktualizace a diagnostika

Pokud je synchronizace nákupů zapnutá, čte a zapisuje do Připomínek (Apple Reminders). Apple může tyto položky synchronizovat prostřednictvím vašeho účtu, včetně sdílených seznamů na iCloudu, podle vašeho nastavení.

Instalace pro Android nainstalované mimo obchod (sideloading) kontrolují nové verze na GitHubu. Instalace z obchodu s aplikacemi používají pro aktualizace svůj obchod. Otevření odkazu na zdroj, podporu nebo poskytovatele kontaktuje daný cíl.

Diagnostické protokoly uchovávají v paměti až 500 záznamů pro aktuální relaci. Známá tajemství jsou maskována. Rozšířené soukromí skryje i URL a adresy, ale volný text může stále obsahovat osobní údaje. Před sdílením si zprávu zkontrolujte. Nic se neodesílá automaticky.

## Vyhledávání podle čárového kódu

Volitelné vyhledávání podle čárového kódu odesílá do Open Food Facts pouze naskenovaný nebo zadaný čárový kód a jazyk aplikace; Open Food Facts obdrží také běžné síťové informace, například vaši IP adresu. Snímky z fotoaparátu zůstávají v zařízení. Váš inventář, místa uložení a data spotřeby se neodesílají. Názvy produktů a skóre z Open Food Facts se ukládají místně s uvedením zdroje v souladu s licencí ODbL; chybějící skóre zůstávají prázdná.

## Oznámení push pro nákupní seznamy

Když jsou pro sdílený nákupní seznam ve Firebase zapnutá oznámení, AvoCook zaregistruje token push zařízení u přenosové služby (relay) na Cloudflare Workers. Nákupní seznamy zůstávají ve Firebase. Přenosová služba ověřuje identitu Firebase volajícího a jeho přístup k seznamu, čte změny seznamu a ukládá technické identifikátory položek, verze seznamů, jazyk oznámení, identifikátory instalací a tokeny push v Cloudflare D1. Názvy produktů neuchovává. Serverová úloha jednou za minutu kontroluje zmeškané změny pomocí servisního účtu Google s přístupem pouze pro čtení. Této přenosové službě se neodesílají žádné přihlašovací údaje k Nextcloudu.

Přenosová služba odesílá obecná oznámení o změnách seznamu prostřednictvím Expo Push Service a Apple Push Notification service nebo Firebase Cloud Messaging, a to i když je aplikace zavřená. Názvy produktů nejsou ve zprávách push obsaženy. Vypnutí oznámení o nákupech nebo opuštění sdíleného seznamu odstraní registraci při příštím připojení zařízení. Registrace vyprší po 90 dnech bez obnovení; záznamy o doručení se odstraňují po dvou dnech. Místní připomínky zásob a časovače vaření se plánují v zařízení.

## Kontakt

S dotazy se obraťte na [repozitář na GitHubu](https://github.com/Logarex/AvoCook) nebo použijte tlačítko pro kontakt v aplikaci.

## Návštěvy webu a zpětná vazba

Web používá GoatCounter na stats.nephoos.com k měření návštěv. GoatCounter popisuje, jaké informace shromažďuje, ve svých [zásadách ochrany soukromí](https://www.goatcounter.com/help/privacy). Toto počítadlo webu je oddělené od aplikace; aplikace nemá žádnou analytiku používání.

Volba Poslat zpětnou vazbu v Nastavení otevře e-mail nebo problém (issue) na GitHubu s vaší zprávou a verzemi aplikace a operačního systému. Před odesláním si ji můžete zkontrolovat. Problémy na GitHubu jsou veřejné. Diagnostika se automaticky nepřipojuje.

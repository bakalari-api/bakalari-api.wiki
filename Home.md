# *OBSOLETE* Aktuální dokumentace přímo v repu

## URL
Vše se odehrává na adrese institutu (školy). Pro zjednodušení budu používat doménu www.example.com. Veškeré API dotazy směřují na `/login.aspx` a to i v případě, že adresa používá nové webové rozhraní next (např. `https://www.example.com/login.aspx`)

## Dotazy
Každý dotaz (vyjma získání tokenu) se skládá z [tokenu](https://github.com/JosefKuchar/bakalari-api/wiki/Vypo%C4%8D%C3%ADt%C3%A1n%C3%AD-Tokenu) (`hx`) a názvu  [modulu](https://github.com/JosefKuchar/bakalari-api/wiki/Moduly) (`pm`), případně dalších parametrů jako například data. Příklad: `https://www.example.com/login.aspx?hx=m_1dM0sdoUC3bKRkMdiyjc9IaOkOPyNvpq66zuwIu2eHUtYvkLwrUtHHPR6iNe1KOtA2HgSZtuoBWdido79VjQ==&pm=rozvrh`. Vrací XML, které je popsáno v [sekci Moduly](https://github.com/JosefKuchar/bakalari-api/wiki/Moduly)
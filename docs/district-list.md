# District mapping list

The workflow standardises the `District` answer by looking it up in this list (inside the **Validate and Classify** Code node, constants `DISTRICTS` and `DISTRICT_ALIASES`).

## Source and review

- The list contains **136 names**: the 135 districts plus the capital, Kampala, as published for 1 July 2020 on the Wikipedia page *Districts of Uganda* (which cites the Ministry of Local Government and the Uganda Bureau of Statistics). It was compared name by name with the code on 5 December 2026: no name is missing and no name is extra.
- Every name was tested in four forms (as written, in upper case, in lower case followed by the word *district*, and with extra spaces) and all 136 match.
- **This is not an official gazette.** Before real use, check it against the current Uganda Bureau of Statistics or Ministry of Local Government list, because districts are created from time to time.
- Some sources quote a larger number (UBOS publishes projections for "146 districts") because they count further units, such as the cities created in 2020 (Arua, Fort Portal, Gulu, Hoima, Jinja, Lira, Masaka, Mbale, Mbarara and Soroti). This workflow uses the 136-name list below and maps a city name to its district. A trailing word *city*, *district*, *dist* or *municipality* is ignored, so `Mbarara City` becomes `Mbarara`. `Fort Portal` is mapped to `Kabarole`.
- Towns and municipalities inside a district (for example Entebbe or Nansana) are **not** mapped. They are flagged `DISTRICT_UNMATCHED` for a person to decide, because the workflow does not guess.

## Spelling variants

Some districts are spelled in more than one way in official and public sources. The standard name used by the workflow is on the right.

| Accepted input (any letter case) | Standard name |
|---|---|
| Kampala City | Kampala |
| Kampala Capital City | Kampala |
| Fort Portal | Kabarole |
| Fort Portal City | Kabarole |
| Kassanda | Kasanda |
| Luwero | Luweero |
| Ssembabule | Sembabule |
| Kibale | Kibaale |
| Madi Okollo | Madi-Okollo |

## Districts by region

### Central (26)

Buikwe, Bukomansimbi, Butambala, Buvuma, Gomba, Kalangala, Kalungu, Kampala, Kasanda, Kayunga, Kiboga, Kyankwanzi, Kyotera, Luweero, Lwengo, Lyantonde, Masaka, Mityana, Mpigi, Mubende, Mukono, Nakaseke, Nakasongola, Rakai, Sembabule, Wakiso

### Eastern (37)

Amuria, Budaka, Bududa, Bugiri, Bugweri, Bukedea, Bukwo, Bulambuli, Busia, Butaleja, Butebo, Buyende, Iganga, Jinja, Kaberamaido, Kalaki, Kaliro, Kamuli, Kapchorwa, Kapelebyong, Katakwi, Kibuku, Kumi, Kween, Luuka, Manafwa, Mayuge, Mbale, Namayingo, Namisindwa, Namutumba, Ngora, Pallisa, Serere, Sironko, Soroti, Tororo

### Northern (38)

Abim, Adjumani, Agago, Alebtong, Amolatar, Amudat, Amuru, Apac, Arua, Dokolo, Gulu, Kaabong, Karenga, Kitgum, Koboko, Kole, Kotido, Kwania, Lamwo, Lira, Madi-Okollo, Maracha, Moroto, Moyo, Nabilatuk, Nakapiripirit, Napak, Nebbi, Nwoya, Obongi, Omoro, Otuke, Oyam, Pader, Pakwach, Terego, Yumbe, Zombo

### Western (35)

Buhweju, Buliisa, Bundibugyo, Bunyangabu, Bushenyi, Hoima, Ibanda, Isingiro, Kabale, Kabarole, Kagadi, Kakumiro, Kamwenge, Kanungu, Kasese, Kazo, Kibaale, Kikuube, Kiruhura, Kiryandongo, Kisoro, Kitagwenda, Kyegegwa, Kyenjojo, Masindi, Mbarara, Mitooma, Ntoroko, Ntungamo, Rubanda, Rubirizi, Rukiga, Rukungiri, Rwampara, Sheema

## How to change the list

1. Open the main workflow and double-click **Validate and Classify**.
2. Edit `DISTRICTS` (add or correct a name) or `DISTRICT_ALIASES` (add `'lower case spelling': 'Standard Name'`).
3. Make the same edit in **Prepare Records**, which contains the same helper block, so the two stay identical.
4. Run **Manual Batch Run** on a copy of your data to check the result before publishing.

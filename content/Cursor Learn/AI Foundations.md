---
title: AI Foundations
---

Wiemy już, że [Cursor Learn](<./index.md>) traktujemy jako źródło dobrze ułożonych materiałów, a nie kurs obsługi jednego narzędzia. W tej części budujemy **model mentalny pracy z AI**. Zaczynamy od tego, jak modele generują tekst, następnie przechodzimy przez ich ograniczenia i koszty, a później dochodzimy do kontekstu, narzędzi i agentów. Lekcje budują na sobie, dlatego warto przejść je po kolei.

Pod każdą lekcją znajdują się **powiązane pojęcia** z [Glossary](<../Glossary/index.md>). Nie są dodatkiem na marginesie, lecz rozszerzeniem terminów, które pojawiają się w materiałach.

## How AI Models Work

Lekcja buduje podstawowy model mentalny tego, czym są duże modele językowe. Możemy myśleć o nich jak o **uniwersalnych interfejsach predykcyjnych**, które na podstawie dostarczonego wejścia generują kolejne tokeny. To użyteczna analogia do API, choć nie oznacza ona deterministycznego działania. W przeciwieństwie do klasycznego oprogramowania model nie wykonuje z góry zapisanej ścieżki, lecz wybiera najbardziej prawdopodobną kontynuację w oparciu o parametry, dane treningowe i bieżący kontekst.

[Link do lekcji](https://cursor.com/learn/how-ai-models-work)

Co warto zapamiętać:

- **Modele są probabilistyczne** — przy tych samych danych wejściowych nie zawsze dostaniemy identyczną odpowiedź. W praktyce oznacza to, że odpowiedzi trzeba oceniać pod kątem jakości, a nie traktować jak wynik funkcji deterministycznej.
- **Wybór modelu ma znaczenie** — modele różnią się jakością, latencją, ceną, oknem kontekstowym i specjalizacją. Te różnice wynikają nie tylko z „inteligencji", lecz także z architektury systemu, rozmiaru modelu i dostępnych trybów wnioskowania.
- **Modalności rozszerzają sposób pracy** — z modelami komunikujemy się tekstem, obrazem, głosem, a czasem również wideo. W praktyce oznacza to, że do zadania możemy dołączyć nie tylko opis, lecz również mockup, screenshot czy transkrypcję rozmowy.

Powiązane pojęcia: [GPT](<../Glossary/GPT.md>), [Transformer](<../Glossary/Transformer.md>), [Attention](<../Glossary/Attention.md>), [Inference](<../Glossary/Inference.md>), [Next-Token Prediction](<../Glossary/Next-Token Prediction.md>).

---

## Hallucination & limitations

Skoro modele przewidują najbardziej prawdopodobną kontynuację, czasem prowadzi je to na manowce. Halucynacja (eng. Hallucination) to sytuacja, w której model **generuje treść brzmiącą wiarygodnie, ale niezgodną z rzeczywistością** — na przykład nieistniejący import, zmyśloną metodę lub błędną konfigurację. Problem nie polega wyłącznie na tym, że model „nie wie". Problem w tym, że potrafi przedstawić błędną odpowiedź z wysoką pewnością stylistyczną.

[Link do lekcji](https://cursor.com/learn/hallucination-limitations)

Co warto zapamiętać:

- **Modele nie zawsze wiarygodnie sygnalizują niewiedzę** — potrafią odpowiedzieć „nie wiem", ale nie powinniśmy zakładać, że zrobią to konsekwentnie. Jeśli brakuje im danych, często wygenerują odpowiedź, która statystycznie wygląda poprawnie.
- **Knowledge cutoff jest tylko jednym źródłem problemu** — brak wiedzy o nowszych bibliotekach zwiększa ryzyko błędów, ale halucynacje pojawiają się również przy starszych technologiach, gdy model miesza wzorce lub zbyt agresywnie uogólnia.
- **Weryfikacja jest częścią workflow** — sugestia modelu powinna uruchamiać sprawdzenie w dokumentacji, kompilatorze, linterze, testach lub samym kodzie. Nie oznacza to jednak, że modele są mało użyteczne. Oznacza to, że wymagają środowiska, które szybko wychwytuje błędy.

Powiązane pojęcia: [Probability Theory](<../Glossary/Probability Theory.md>).

---

## Tokens & pricing

Tokeny to **jednostki, na których model operuje podczas przetwarzania tekstu** i które są używane do rozliczeń w większości API. Nie są tożsame ze słowami, ponieważ tokenizer dzieli tekst na fragmenty zależne od konkretnego modelu. Czasem całe słowo jest jednym tokenem, a czasem zostaje rozbite na kilka części. Lekcja pokazuje, jak tokeny wpływają jednocześnie na koszt, szybkość i sposób generowania odpowiedzi.

[Link do lekcji](https://cursor.com/learn/tokens-pricing)

Co warto zapamiętać:

- **Wyróżniamy tokeny wejściowe i wyjściowe** — wejściowe to prompt, historia rozmowy i dodatkowy kontekst, a wyjściowe to treść generowana przez model. U wielu dostawców tokeny wyjściowe są wielokrotnie droższe od wejściowych, ale proporcje zależą od modelu, trybu i platformy.
- **Koszt wynika z architektury użycia, nie tylko z długości promptu** — znaczenie ma nie tylko to, ile wyślemy tekstu, ale również to, jak długie odpowiedzi generujemy, jak często odświeżamy kontekst i czy korzystamy z cache albo narzędzi.
- **Streaming odzwierciedla sekwencyjne generowanie** — odpowiedź pojawia się token po tokenie, ponieważ model generuje ją krok po kroku. W praktyce poprawia to UX i pozwala szybciej zatrzymać model, gdy zaczyna iść w złą stronę.

Powiązane pojęcia: [Tokenizer](<../Glossary/Tokenizer.md>).

---

## Context

Jakość odpowiedzi modelu zależy przede wszystkim od tego, **jak zbudujemy cały kontekst**, a nie wyłącznie od samego wording promptu. Prompt jest częścią kontekstu, podobnie jak instrukcja systemowa, historia rozmowy, dołączone pliki, wyniki narzędzi czy obrazy. Lekcja trafnie przesuwa uwagę z „magicznych promptów" na szersze zarządzanie informacjami, które faktycznie trafiają do modelu.

[Link do lekcji](https://cursor.com/learn/context)

Co warto zapamiętać:

- **System prompt i user prompt to elementy większej całości** — kontekst ma strukturę i zwykle obejmuje wiele warstw. Oprócz naszych wiadomości narzędzie może automatycznie dołączyć pliki, output terminala, błędy lintera czy inne sygnały ze środowiska pracy.
- **Kontekst rośnie z każdą turą** — każda wiadomość oraz część danych zwracanych z narzędzi zwiększają objętość roboczej pamięci modelu. W praktyce im dłuższa rozmowa, tym trudniej utrzymać wysoką jakość i spójność odpowiedzi bez świadomego zarządzania kontekstem.
- **Limit kontekstu nie zawsze kończy się prostym błędem** — po przekroczeniu okna kontekstowego żądanie może zostać odrzucone, ale wiele narzędzi wcześniej ucina, streszcza albo kompresuje starsze fragmenty rozmowy.

Powiązane pojęcia: [Context Window](<../Glossary/Context Window.md>), [Context Engineering](<../Glossary/Context Engineering.md>), [Embedding](<../Glossary/Embedding.md>), [Compaction](<../Glossary/Compaction.md>).

---

## Tool Calling

Modele nie muszą ograniczać się do samego generowania tekstu. Dzięki wywoływaniu narzędzi (eng. Tool Calling) mogą **zlecać wykonanie operacji poza sobą** — odczyt plików, uruchomienie testów, wyszukiwanie w kodzie czy pobranie danych z zewnętrznego systemu. Nie chodzi jednak o to, że model „sam wykonuje kod". Zwykle model generuje ustrukturyzowane żądanie użycia narzędzia, a właściwą akcję wykonuje aplikacja.

[Link do lekcji](https://cursor.com/learn/tool-calling)

Co warto zapamiętać:

- **Mechanika jest wieloetapowa** — model generuje `tool call` jako część swojej odpowiedzi, aplikacja wykonuje narzędzie, a rezultat wraca do kolejnego kroku jako nowy kontekst wejściowy. To ważne, ponieważ oddziela decyzję modelu od faktycznego wykonania operacji.
- **Koszt narzędzi jest pośredni i bezpośredni** — definicje narzędzi oraz zwracane przez nie dane powiększają kontekst, a więc zwiększają zużycie tokenów. Jednocześnie niektóre platformy dodatkowo rozliczają samo użycie narzędzi, na przykład wyszukiwanie lub uruchamianie kontenerów.
- **MCP (Model Context Protocol) to otwarty protokół integracyjny** — warto myśleć o nim jak o wspólnym języku łączenia modeli z narzędziami, choć nie mamy gwarancji pełnej interoperacyjności między wszystkimi hostami i serwerami. Standard się rozwija, a praktyczne wsparcie zależy od konkretnej implementacji.

Powiązane pojęcia: [Tool Calling](<../Glossary/Tool Calling.md>), [Model Context Protocol (MCP)](<../Glossary/Model Context Protocol (MCP).md>).

---

## Agents

Agent to nie tyle pojedynczy model, ile **system zbudowany wokół modelu** — z narzędziami, pamięcią roboczą, pętlą decyzyjną i zasadami zatrzymania. Skrót „tools in a loop" jest dobrym punktem wyjścia, bo pokazuje sedno: model analizuje stan zadania, decyduje o kolejnym kroku, korzysta z narzędzi i na podstawie wyniku podejmuje następną decyzję. Dzięki temu zamiast opisywać każdy krok ręcznie, możemy delegować cel i oceniać rezultat.

[Link do lekcji](https://cursor.com/learn/agents)

Co warto zapamiętać:

- **Zmiana roli dotyczy systemu pracy, nie tylko interfejsu** — korzystając z agentów, przesuwamy się z poziomu ręcznego wykonywania zadań w stronę delegowania, nadzoru i weryfikacji. Nadal jednak to my odpowiadamy za jakość, bezpieczeństwo i zgodność zmian z intencją.
- **Agenci mają wyraźne granice skuteczności** — dobrze radzą sobie z zadaniami o jasnym celu i rozpoznawalnych wzorcach, takimi jak testy, refaktoring czy analiza kodu. Słabiej wypadają tam, gdzie potrzebne jest głębokie zrozumienie systemu, nietypowy debugging albo precyzyjne decyzje produktowe.
- **Agent to nie „szybszy chat", lecz warstwa orkiestracji** — jego zachowanie zależy nie tylko od modelu, ale również od zestawu narzędzi, uprawnień, pamięci, promptów sterujących i polityki kontroli. Oznacza to, że jakość agenta projektujemy na poziomie całego harnessu, a nie wyłącznie wyboru modelu.

Powiązane pojęcia: [Agent](<../Glossary/Agent.md>), [Agent Harness](<../Glossary/Agent Harness.md>).

# flashcards4u
[www.flashcards4u.com](http://www.flashcards4u.com) is a test-driven, Java Spring Boot app. 
It can load content on any subject into digital flashcards for studying convenience. 

I built flashcards4u to learn the Spring Boot framework, but it was also instrumental in achieving lifetime
certification in French at B2 level. As of 2026, the hosted app serves my english-to-french content.

<p align="center">
  <img src="./docs/images/flashcards4u-peeking-stack-compressed.jpg" height="300" style="margin-right: 10px;" />
</p>

<p align="center"><em>Click the card to toggle between front and back. Click the 'next' button to view the subsequent card.</em></p>

## Architecture

### Technology
* Java 21
* Spring Boot 3.4.0
* Maven 3

### Project Structure
```
flashcards4u/                            # project root
├── pom.xml                              # configuration and dependencies
├── mvnw                                 # Maven wrapper
│   
├── src/main/java/.../flashcards4u/      # java package
│   │
│   ├── controller/                      # HTTP concerns
│   │   ├── DeckController.java          # REST endpoints
│   │   └── RootController.java          # serves index.html to frontend
│   │
│   ├── exception/                       # custom exceptions mapped to HTTP status codes
│   ├── model/                           # domain objects (internal representation of data)
│   ├── response/                        # data transfer objects (DTOs) for JSON serialization
│   └── service/                         # business logic
│
├── src/main/resources/
│   ├── application.properties           # app configuration
│   └── static/                          # static resources
│       ├── csv/                         # flashcard content (serialized data)
│       ├── index.html                   # frontend entry point
│       ├── main.css                     # styles
│       ├── jquery.min.js                # bundled jQuery
│       └── source.js                    # frontend logic (AJAX, card rendering, animations)
│
└── src/test/                            # test suite
```

## Development

### Validate your environment and dependencies
```
java -version    # must be 21+

./mvnw -version  # verify Maven wrapper works
```

### Build
```
./mvnw clean package

java -jar target/flashcards4u-4.0.0-SNAPSHOT.jar
```

### Configure
The app uses Spring Boot defaults. 
To customize settings, edit `src/main/resources/application.properties`. For example, add `server.port=9090`.

### Run
* From command line: `./mvnw spring-boot:run`
* Navigate to `http://localhost:8080/` in browser

### Test
```
./mvnw test

# run a single test class
./mvnw test -Dtest=DeckServiceTest

# run with Maven debug output
./mvnw test -X

# build from scratch and execute tests
./mvnw clean test
```

### Troubleshooting

* **`./mvnw: Permission denied`:** The Maven wrapper script needs execute permission. Run `chmod +x mvnw`.
* **`404` for a deck:** The deck name in the URL must be a key in `DECK_PATHS` in `DeckController.java`.
* **CSV file not found at runtime (`500`):** Paths in `DECK_PATHS` are resolved from the classpath root. Ensure the CSV file is in `src/main/resources/static/csv/` and the path matches (e.g., `static/csv/english_to_french.csv`).
* **CSV parsing errors (`500`):** Verify the CSV has the required header (`question,answer,category`) and that no field values contain `"`, `<`, or `>`.

## Flashcard Content Sources

Content is served from CSV files that anyone can type from scratch or generate using LLM agents.
The structure is very constrained: three required fields, no conversion of values to types.

### To add or change a deck
- Add a CSV file with the header `question,answer,category` to `src/main/resources/static/csv/`.
- Add a key-value pair to `DECK_PATHS` in `DeckController.java` that maps a deck name to the CSV file.
- Update the url in `source.js` to use the new deck name.

The below example would serve three flashcards to the frontend.
```csv
question,answer,category
a cat,un chat,nouns
demanding,exigeant(e),adjectives
thirty,trente,numbers
```

### API

The backend exposes an endpoint for retrieving a deck:
- **`GET /v1/decks/{deckName}`**

For example: GET /v1/decks/english-to-french.

It returns a shuffled deck of flashcards parsed from the CSV file associated with the `deckName`.

Example response:
```json
{
  "cards": [
    { "id": 1, "question": "a cat", "answer": "un chat", "category": "nouns" },
    { "id": 2, "question": "demanding", "answer": "exigeant(e)", "category": "adjectives" },
    { "id": 3, "question": "thirty", "answer": "trente", "category": "numbers" }
  ]
}
```

Errors:
- `404` if the deck name is not a key in `DECK_PATHS`.
- `500` if the deck's CSV file is missing or cannot be parsed.

### Character restrictions and transformations

CSV and HTML have different character constraints. Some things that could be stored in a CSV file cannot be served well via HTML and vice-versa. To ensure readability in the browser...

- **forbidden characters (validated in test suite):** `<`, `>`, `"`

- **transformations:** The app transforms `backticks` to `commas` so that you can add a comma to a flashcard, even though it is reserved as a separator in CSV files.

### Why use CSV files instead of a database? 

- Reduces unnecessary complexity and overhead.
- Eases CRUD operations across hundreds or thousands of human-readable items.

_For me, the creation of a flashcard is just as impactful as the review. 
It forces me to write out the logic, which crystallizes the learning.
And flashcards should be easy to evolve to capture deeper understanding as one learns.
So the CSV format is ideal for my use case. Additionally, CSV files are easy for non-developers to update._

## Future Development
* Agentic harness and LLM integration so user can get additional context about the topic of a flashcard without leaving the app
* User can filter by category and deck

# Japanese Registered Corporations in Fukuoka Prefecture NTA Directory (2026 Sample)

Zero dependency MIT Python CLI and 50 row zero PII open sample extracted from the live SpecStream dataset (194,598 verified records as of December 2026). Every row includes a verifiable public source URL with zero personal emails or phone numbers.

Download the full 194,598 row CSV and Excel dataset on SpecStream:

* Full verified dataset: [https://specstream.ai/data/jp-houjin-lists/houjin-fukuoka](https://specstream.ai/data/jp-houjin-lists/houjin-fukuoka)
* Full vertical directory: [https://specstream.ai/data/jp-houjin-lists](https://specstream.ai/data/jp-houjin-lists)
* Ready CSV dataset catalog: [https://specstream.ai/data/lists](https://specstream.ai/data/lists)
* Live API and MCP documentation: [https://specstream.ai/docs/api](https://specstream.ai/docs/api)

## Usage

```bash
git clone https://github.com/Specstreamai/jp-houjin-fukuoka-nta-cli.git
cd jp-houjin-fukuoka-nta-cli
python3 cli.py --limit 10
python3 cli.py --search "a" --json
python3 cli.py --live
```

## Schema

| Column | Description |
|---|---|
| `法人名` | Verified field from the live SpecStream jp houjin lists dataset |
| `法人番号` | Verified field from the live SpecStream jp houjin lists dataset |
| `法人種別` | Verified field from the live SpecStream jp houjin lists dataset |
| `都道府県` | Verified field from the live SpecStream jp houjin lists dataset |
| `市区町村` | Verified field from the live SpecStream jp houjin lists dataset |
| `英語表記` | Verified field from the live SpecStream jp houjin lists dataset |
| `状態` | Verified field from the live SpecStream jp houjin lists dataset |
| `指定年` | Verified field from the live SpecStream jp houjin lists dataset |
| `Source` | Verified field from the live SpecStream jp houjin lists dataset |

## Coverage

* Sample rows included: 50
* Total verified rows in full dataset: 194,598
* Sample license: MIT (code) and CC BY 4.0 (sample data, attribution to SpecStream at https://specstream.ai/data/jp-houjin-lists)

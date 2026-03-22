# claude-max-swiss

Concept for a tool that automatically flags duplicate expenses in Swiss bank CSV exports.

## Why this idea?
Many people in Switzerland manually check their monthly bank CSV exports (from UBS, Credit Suisse, PostFinance, etc.) to find duplicate charges (e.g., same transaction appearing twice due to processing delays). This is time-consuming and error-prone.

## How it would work (concept only)
A simple web tool where you:
1. Upload your bank CSV export
2. The tool scans for transactions with identical:
   - Amount (to 2 decimal places)
   - Date (within 3 days)
   - Merchant name (after cleaning common variations like "ZURICH HB" vs "ZURICH HBF")
3. It highlights potential duplicates for review

## My role as maintainer
I am the sole maintainer of this project idea. I actively:
- Update this specification based on feedback from Swiss finance forums (like moneyland.ch comments)
- Monitor for similar open source tools to avoid duplication
- Welcome contributions (though none have been made yet as this is at concept stage)

License: MIT (would apply if coded)

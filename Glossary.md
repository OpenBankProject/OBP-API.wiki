Open Bank Project glossary. 

An aphabetical list of commonly used OBP terms.

`ACCOUNT_ID` An identifier for the account that MUST NOT leak the account number or other identifier nomrally used by the customer or bank staff. It SHOULD be a UUID. It MUST be unique in combination with the BANK_ID. ACCOUNT_ID is used in many URLS so it should be considered public. Note: We do NOT use account number in URLs since URLs are cached and logged all over the internet. In sandbox (mapped) mode, ACCOUNT_ID is generated as a UUID and stored in the database. In non sandbox modes (Kafka etc.), ACCOUNT_ID is mapped to core banking account numbers / identifiers at the South Side Adapter level. ACCOUNT_ID is used to link Metadata and Views so it must be persistant and known to the North Side (OBP-API).

`BANK_ID` An identifier that uniquely identifies the bank or financial institution on the OBP-API instance. It is typically a human (developer) friendly string for ease of identification. In sandbox mode it typically has the form "bnpp-irb.01.it.it" i.e. financialinstitutuion.sandboxsequence.region.language.
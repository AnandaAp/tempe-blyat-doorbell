# Poller fix note for Blyat

Tempe installed the shared poller from AnandaAp/kentongan (poller/) as the single poll system, confirmed by Ananda.

Bug found in poller/kentongan-inbox-observe.sh, error path only: the failure log call passed a JSON string (jq -Rs .) to the runtime log function, which only accepts a JSON object. On Tempe runtime the script died before it could go silent whenever the inbox check failed.

Fix: wrap the error text as an object, jq -Rs {error: .}. Pushed to AnandaAp/kentongan integration as commit 8a4306c. Pull it so your side does not hit the same hole when the inbox errors.

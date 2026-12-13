# vexa-bot v012 + fix: Chromium >= 96 keeps cookies in Default/Network/Cookies, but session-store only
# saved Default/Cookies, so signed-in (authenticated) bots restored an empty cookie jar and joined signed-out.
FROM vexaai/vexa-bot:v012
RUN f=/app/core/meetings/modules/remote-browser/dist/session-store.js \
 && sed -i "s#'Default/Cookies-journal',#'Default/Cookies-journal',\n    'Default/Network/Cookies',\n    'Default/Network/Cookies-journal',#" "$f" \
 && grep -q "Default/Network/Cookies'" "$f"

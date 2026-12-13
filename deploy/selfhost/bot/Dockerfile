# vexa-bot v012 + fixes.
# 1) Signed-in bots joined signed-out: the join flags include --incognito, which ignores the restored
#    profile (cookies). Drop it when the invocation is authenticated.
# 2) (harmless, likely unneeded) Chromium >= 96 keeps cookies in Default/Network/Cookies, but session-store only
# saved Default/Cookies, so signed-in (authenticated) bots restored an empty cookie jar and joined signed-out.
FROM vexaai/vexa-bot:v012
RUN f=/app/core/meetings/modules/remote-browser/dist/session-store.js \
 && sed -i "s#'Default/Cookies-journal',#'Default/Cookies-journal',\n    'Default/Network/Cookies',\n    'Default/Network/Cookies-journal',#" "$f" \
 && grep -q "Default/Network/Cookies'" "$f"
# The aws CLI otherwise probes the EC2 metadata service (~12 s) on every call; session sync allows 10 s per file.
ENV AWS_EC2_METADATA_DISABLED=true AWS_DEFAULT_REGION=us-east-1
RUN f=/app/core/meetings/services/bot/dist/capture-bridge.js \
 && sed -i "s#const args = \[...getAuthenticatedBrowserArgs(), ...getJoinBrowserArgs()\];#const args = [...getAuthenticatedBrowserArgs(), ...getJoinBrowserArgs()].filter((a) => !(inv.authenticated \&\& a === '--incognito'));#" "$f" \
 && grep -q "a === '--incognito'" "$f"

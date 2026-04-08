---
source_url: https://developer.salesforce.com/tbid-global-nav-module.js
---
let BASE\_URL = window?.process?.env?.DSC\_API\_DOMAIN;
let COMMUNITY\_URI = window?.process?.env?.TBID\_BASE\_URL;
let TBID\_API\_BASE\_URL = window?.process?.env?.TBID\_API\_BASE\_URL;
if (!BASE\_URL || !COMMUNITY\_URI || !TBID\_API\_BASE\_URL) {
const isProduction = window.location.host === "developer.salesforce.com";
BASE\_URL = `${window.location.protocol}//${window.location.host}`;
TBID\_API\_BASE\_URL = `${BASE\_URL}/tbid`;
COMMUNITY\_URI = isProduction
? "https://trailblazer.me"
: "https://trailblazer-stage.digital.salesforce.com";
}
let fetchUserInfoPromise;
// Fetches userInfo at most once; subsequent calls will all resolve/reject with the same value
// as the first call, and will \_only\_ resolve/reject after that first call resolves/rejects.
// NOTE: This is required to prevent flashes of content in the global nav when `isUserAuthenticated`
// would otherwise resolve \_before\_ `getUserInfo`; the former \_must\_ resolve after the latter to
// prevent the flash (`getUserInfo` is always called first but does not always resolve first without
// this synchronization; it's also unnecessarily called multiple times, so this prevents dupe requests).
// The current use of this method assumes (1) that `isUserAuthenticated' is always called after
// `getUserInfo` and (2) that there is no later need to fetch new userInfo for the global nav menu.
// Currently those assumptions are true; if they change, this will likely break something.
// Note that not resolving `isUserAuthenticated` until after `getUserInfo` resolves as here is the
// strategy recommended by the global nav team right now: https://salesforce-internal.slack.com/archives/C04HSTGPZ6H/p1682643287974089?thread\_ts=1682549821.106169&cid=C04HSTGPZ6H
const fetchUserInfoSynchronized = async () => {
if (!fetchUserInfoPromise) {
fetchUserInfoPromise = fetchUserInfo();
}
return await fetchUserInfoPromise;
};
const fetchUserInfo = async () => {
try {
const res = await fetch(`${TBID\_API\_BASE\_URL}/userinfo`);
if (res.ok) {
const userInfoJson = await res.json();
if (userInfoJson.dsc\_auth\_error) {
return;
}
return userInfoJson;
}
} catch (error) {
console.error("Error fetching user info in tbid module:", error);
}
};
const iisTbid = {
getAuthLoginUrl: () => Promise.resolve(`javascript:window.\_\_startTbidLogin()`),
getAuthLogoutUrl: () => Promise.resolve(`javascript:window.\_\_startTbidLogout()`),
getProfileUrl: () => Promise.resolve(`${COMMUNITY\_URI}/id`),
getSettingsUrl: () => Promise.resolve(`${COMMUNITY\_URI}/settings`),
getUserInfo: fetchUserInfoSynchronized,
isUserAuthenticated: async () => {
const userInfo = await fetchUserInfoSynchronized();
return userInfo?.user\_id ? true : false;
},
};
export default iisTbid;

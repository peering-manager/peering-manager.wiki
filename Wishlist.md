# Wishlist

This page is here for people to drop their ideas about features or the ways somethings should work in Peering Manager. Feel free to edit it but do not delete other people ideas.

## Unsorted

  * Discover missing sessions (e.g. existing peering partner joins an IXP your own ASN is already present at / joined with second router to IXP) and/or highlight missing sessions of current peering partners in "Internet Exchanges -> Available Peers" list
  * Discover abandoned peerings (BGP is down, network left IXP) (Might require all peers to have clean PDB entry)
  * ...
  * Integrate something like [AS-Stats](https://github.com/manuelkasper/AS-Stats) or even [Kentik](https://www.kentik.com/)
  * Update peering sessions details using BMP messages

## Need more details

  * Display PDB data in "Autonomous Systems"

## Accepted (can create issue for feature request with details)

  * Notify peer when peering session is down
  * Notifications about different stuff (discovered/abandoned sessions/configuration deployed) (email, telegram, slack)
  * Generate IRR objects

## Work In Progress

## Implemented

  * In "Autonomous Systems" display all sessions with that network ([commit](https://github.com/respawner/peering-manager/commit/4288b6e1891fffe7a5e2b7fbad5b9eda26fd286f))
  * Auto discovery of existing peering sessions (based on IX prefixes) ([commit](https://github.com/respawner/peering-manager/commit/31e080e6636acad8e9e58c1df50ea3b6fd6428c3))
  * Bulk delete peering sessions, AS, etc. ([commit](https://github.com/respawner/peering-manager/commit/04e199e5c90cae81b14a03dafdc62638c5d2136d))
  * Feature to enable/disable peering sessions ([commit](https://github.com/respawner/peering-manager/commit/b586de45fad8c8c0a581e20fdfb3fe65976021fa))
  * Peering sessions states ([commit](https://github.com/respawner/peering-manager/commit/5c89de2d99fc9ecc65d9b73087604856025c919c))
  * Add a password to peers which require it ([commit](https://github.com/respawner/peering-manager/commit/d433bf14a61023453295aa2dc280c4e9c3c7ee2d))
  * Document private peerings (non-IXP) and upstream peerings (IP transit) ([commit](https://github.com/respawner/peering-manager/commit/aa5f2ef63a99f4bf6416a24bbbe6c57e055ae3cb))
  * BGP import/export policies ([commit](https://github.com/respawner/peering-manager/commit/2808e658ea270c258f9087759dc3e1b963b7dc0e))
  * Display common peering points with third-party ASN ([commit](https://github.com/respawner/peering-manager/commit/e5a12f91c281db17298584170c4fba9084120062))
  * Expose an API to be able to use Peering Manager from in-house code ([commit](https://github.com/respawner/peering-manager/commit/b61119b92b688e39af73d9340191b9e4c9fbc9cb))
  * More info for AS and IX (eg. contact details) ([commit](https://github.com/respawner/peering-manager/commit/314cb13c64ed8d2e0eab137b6166770a9628c94e))
  * Generate prefix list for each AS ([commit](https://github.com/respawner/peering-manager/commit/d5a3056e5954d35afbd7864e4d07134f03dbeb6a))
  * Discover missing sessions (e.g. existing peering partner joins an IXP your own ASN is already present at / joined with second router to IXP) and/or highlight missing sessions of current peering partners in "Internet Exchanges -> Available Peers" list ([commit](https://github.com/respawner/peering-manager/commit/0e2e99af69efee2d50ac0f24327e5b6db1fadaaf))
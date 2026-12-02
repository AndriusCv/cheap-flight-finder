# Cheap Flight Finder

A Claude plugin that finds the cheapest **real, bookable** flight options and ranks them by **true total cost**.

It searches on two tracks — flight search engines *and* each carrier's own website — then hunts for promo codes and discounts, adds bag and seat fees, and hands back a short ranked list. Every price it reports is one it actually saw; anything it couldn't verify is marked as unverified.

## What it does

- Asks only for the trip details it's missing (route, dates, flexibility, travellers, bags, cabin, discount eligibility)
- Checks nearby and cross-border airports
- Compares search engines with airline sites flight by flight, and prices each direction separately on round trips
- Looks for verified promo codes, plus student, membership, loyalty and credit-card discounts
- Calculates the true total, including bags and seat fees
- Presents a short ranked list with booking links and any caveats

## Install

### Claude Code

```
/plugin marketplace add <your-github-username>/cheap-flight-finder
/plugin install cheap-flight-finder@cheap-flight-finder
```

### Claude app (skill only)

Download `skills/cheap-flight-finder/` as a zip and upload it under **Settings → Capabilities → Skills**.

## Usage

Just ask, for example:

> Find me cheap flights from Vancouver to Lisbon in March, carry-on only.

The skill triggers on any request to find, compare or price flights.

## Structure

```
.claude-plugin/
  plugin.json        # plugin manifest
  marketplace.json   # makes this repo installable as a marketplace
skills/
  cheap-flight-finder/
    SKILL.md         # the skill itself
```

## License

MIT

This page shares resource usage information from the institutions running Open ONI in production. Please contact us on Slack with information to share with the community here.

**Contents**

- [Historic Oregon Newspapers](#historic-oregon-newspapers)
- [Nebraska Newspapers](#nebraska-newspapers)
- [North Carolina Newspapers](#north-carolina-newspapers)
- [Pennsylvania Newspaper Archive](#pennsylvania-newspaper-archive)

## Historic Oregon Newspapers
Oregon runs Open ONI on Red Hat Enterprise Linux 9 in a monolithic configuration, not through Docker.

When      | CPU        | Memory | Storage         | Pages
----------|------------|--------|-----------------|------------
2018-2022 | Two vCPUs  | 6GB    | See notes below | 1.2 million
2022-2024 | Two vCPUs  | 10GB   | See notes below | 2 million
2024-     | Four vCPUs | 16GB   | See notes below | > 3 million

UO is probably a good baseline - we get a ton of traffic for our server's power, especially when you look at the number of bots we let spider things.

- We have over 3 million unique newspaper pages. More than half are color. Color pages use about 3x the RAM and CPU as monochrome.
- In any given week, we see roughly 35,000 user page requests, but roughly *twenty* times that many bot page requests
  - To be clear, I'm not talking about asset requests. I'm talking about HTML requests, and specifically for individual newspaper page views (since those are the easiest to find bot traffic against)

*Server*: To power this, our server has 4 vCPUs and 16 gigs of RAM.

As of mid-2026, this server runs Caddy and [TPS](https://github.com/uoregon-libraries/turnstile-proxy-server) in front of Apache (using the Django wsgi stuff) for bot protection; misbehaving bots wrecked our previously very strong history of stability. The server also runs the rest of the stack: MariaDB, Solr, RAIS, and ongoing batch ingests when those are ready (usually a few a week). i.e., it's a monolith with all services running on a single VM.

*Bots*: The TPS protection is blocking misbehaving bots only: those which don't read `robots.txt` (and won't bother reading our published sitemap). We block `/search`, `/data`, `/issues` (the calendar view), all titles' "View Front Pages" view (see [issue 643](https://github.com/open-oni/open-oni/issues/643), there's a major performance problem on those pages), and all large downloads (JP2, XML, PDF) requested by actual browsers (or dishonest harvesters trying to pretend they're a browser). Otherwise we allow all AI harvesters and SEO bots.

All HTTP traffic comes in through an HAProxy cluster. We're not doing anything fancy there, but it does have some multi-app rules for the extremely egregious misbehaving spiders (currently I believe this is just tencent's IP ranges). All other rules are just living in Caddy, and kept to a minimum.

*Solr*: Our instance is allocated 4GB of RAM. This has had to change dramatically in the past three years or so, due to aggressive spidering. We've seen a massive drop in Solr queries since implementing TPS, however, so this might be more than necessary for others. It's hard to say how much RAM we need for our content vs. how much we *thought* we needed, but which was only there to handle the awful spidering.

*Storage*: If coded to NDNP spec minimums, and monochrome, an okay ballpark is probably one terabyte per 25,000 pages. Our page count is a bit misleading since a lot of them have no TIFFs - born-digital issues are much easier to store.

Solr, MySQL, and word coordinates can use a fair amount of storage with big collections (~200 gigs for us), but it's a very small fraction of the storage needed just for the JP2s (we're holding 12 terabytes of batches, probably more than half of which is JP2s since we don't have TIFFs on the web-attached mount).

When we were running at about 1 million unique pages, it should come as no surprise that our storage needs were roughly half, Solr needed less than a gig of RAM, and the server itself ran with about 6GB of RAM.

## Nebraska Newspapers
Nebraska runs Open ONI on a CentOS 7 KVM virtual server with Apache, Solr, and MariaDB running natively and RAIS running via Docker. Apache and MariaDB configuration has been customized, but Solr is running with the default 512m heap.

CPU | Memory | Storage | Pages
----|--------|---------|------
16 vCPUs | 8GB | 4.6TB | 570,000

The Open ONI-related processes are using around 2.6GB of RAM:
- 1.4GB for MariaDB (largely due to custom config)
- 600MB for RAIS
- 350MB for Solr
- 300MB for Apache + Django via mod_wsgi with the default number of processes and `maximum-requests=10000`

All our pages are NDNP-spec, monochrome, with only JP2s images.

## North Carolina Newspapers

North Carolina Digital Heritage Center (NCDHC) runs Open ONI in a Docker environment (MariaDB, RAIS).

 CPU | Memory  | Storage | Pages |
-----|---------|---------|-------|
4 core VM|16GB (8GB Swap)|23TB|2.9 million (March 2022)|

As of March 2022, pages served by Open ONI get ~12,500 views per day. All page batches are NDNP-spec except the TIFF derivative has been removed in favor of JP2. Almost all JP2s are monochrome; estimated 10-20% are full-color.

## Pennsylvania Newspaper Archive
Penn State runs Open ONI in a Docker environment.

CPU | Memory | Storage | Pages
----|--------|---------|------
Four CPUs | 32GB | 11TB | 1.1 million

Memory usage is showing at 8.27Gb w/ a load average of 0.26.

We also have a fairly large number of TIFFs that are still in the batches. We’re planning to dump them sometime this spring and rebag the batches.
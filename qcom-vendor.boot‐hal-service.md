This service will check for boot status like ota etc.

It is depending on /misc partition.

looked like misc partition is a fat partition but not tested with new fat fs. Instead, dump from ufs and write into sd card can by pass this hang-up.
## NAME

    zbpanidconflictflood - Creates PANID conflicts causing devices to drop off the target PAN

## SYNOPSIS

    x

## DESCRIPTION

    Generates a series of beacons on the same channel as the target with the same PANID as the target, causing the target PAN's controller to re-align the PAN to a new PAN ID.  This message must go out to all members of the PAN so that members know the new PAN ID.  The flood causes this to happen too rapidly for the low-powered devices to keep up and they eventually (after about 30 seconds) drop off from the network.
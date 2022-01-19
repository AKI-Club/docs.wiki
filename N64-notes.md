This document covers notes specific to AKI Corporation's Nintendo 64 games.

# Texture Formats
## "AKI Texture"
Identified by the magic characters `TEX` followed by an `00` byte (`54 45 58 00`).

This is more of a container format, typically used for user interface elements in the menus. The name is unofficial, because just calling them "TEX files" was bound to lead to some sort of confusion.

todo: details

## CITexture
"CI" stands for "Color Index". On the Nintendo 64, there are two primary CI texture formats: 4 bit (16 colors) and 8 bit (256 colors).

The palette for these textures is often stored separately.

todo: details

## ITexture
"I" stands for "Intensity". These textures are not often used in AKI games, but they do exist.

todo: details

# Model Format
Surprisingly, the model format has stayed pretty much similar between the six N64 games.

todo: actual format details
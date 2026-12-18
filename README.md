# Aura AQ 2.0

I already have a touchscreen on my nightstand. I use it to check the CO₂ in the bedroom. So why am I still reaching for my phone to turn off the light?

That’s how I got started on **Aura AQ 2.0**. With the new firmware, you’ll be able to use your **4.3-inch Aura AQ** or **7-inch Aura XL** to check the air in other rooms and control devices through [Aura AQ Hub](https://makerworld.com/en/crowdfunding/467-aura-aq-hub).

**Aura AQ 2.0 is still in development.** I’ll open-source the firmware here by release day. If you’re looking for firmware to install today, use [Aura AQ 1.x](https://github.com/21cncstudio/project_aura).

![Aura AQ with the 2.0 interface showing the living room’s CO₂ reading, a graph and six device controls.](assets/aura-aq-2.0-controls.jpg)

*The 2.0 interface I’m testing on my Aura. I used AI to edit the photo.*

## Which firmware should I use?

If you use your Aura on its own or send readings to Home Assistant over MQTT, you can stay on **1.x**. It’s already open source and works on both screen sizes.

If you’re planning to add a Hub, you can keep the Aura you’ve already built. **2.0** is the firmware that will connect it to the Hub.

## What works on my prototype?

1. On the Aura, I open **Settings → Connect to Hub**.
2. On the Hub, I tap **Add Aura**. It finds nearby Auras over Bluetooth. I pick mine and choose a room.
3. The Hub passes the Wi-Fi and MQTT settings to the Aura. Once it connects, I can see that room’s readings on the Hub.

![The Add Aura screens on the Hub. Two nearby monitors appear on the left. On the right, I’ve selected the kids’ room.](assets/aura-aq-pairing.png)

After pairing, the Aura and the Hub talk to each other over the home network. You don’t need an Aura Link subscription for that.

## What I’m working on for the Aura screen

**Readings from other rooms.** Say you’ve just gone upstairs after dinner. Did the particle levels in the kitchen come back down after cooking? You’ll be able to check on the Aura next to your bed. The kitchen Aura sends its readings to the Hub, and the Hub passes them on to the bedroom Aura. The bedroom Aura keeps measuring the air right there beside you.

**Different buttons on each Aura.** You’ll choose the controls for each screen in the Hub settings. I’d put the workbench light and the extractor plug on the workshop Aura. I’d put the workbench light on the bedroom Aura too. If I forget to turn it off, I can do it from bed.

For direct Zigbee control, the light or plug pairs with the Hub’s Zigbee coordinator. When you tap a button on the Aura, the Hub will send the command to the device.

**Alerts.** If the leak sensor in the kitchen goes off while you’re upstairs, I want the warning to show up on the bedroom Aura as well as on the Hub. I’m still working on that part.

## How will updates work?

You’ll be able to update both the Aura and the Hub **for free over USB or through the web dashboard**. Once you’ve downloaded the file, you can install it over USB without an internet connection.

If you have four Auras around the house, you can probably guess why I’m also testing updates from the Hub. With an optional [Aura Link](https://link.aura-aq.com/demo) subscription, you’ll be able to start the update on the Hub. It’ll download the firmware and update the Auras one at a time.

## I’ll need your help on GitHub again :)

[Found a bug in 2.0?](https://github.com/21cncstudio/project_aura_aq_2/issues/new?template=bug-report.md) Tell me which screen size you have, what you tapped and what happened. If the Hub was involved, tell me what you saw there too.

[Have an idea?](https://github.com/21cncstudio/project_aura_aq_2/issues/new?template=feature-request.md) I’d love to hear which controls you’d put on the Aura in each room. Once the code is here, please share your fixes and additions too.

For help with the original firmware, [open an issue in the Aura AQ 1.x repository](https://github.com/21cncstudio/project_aura/issues). If you’re building your first Aura or want to show us your setup, [join us on Discord](https://aura-aq.com/discord).

[Aura AQ models and build guides](https://aura-aq.com/devices/aura-aq) · [The Hub story on MakerWorld](https://makerworld.com/en/crowdfunding/467-aura-aq-hub) · [Planned screenless satellites](https://aura-aq.com/products/aura-satellites)

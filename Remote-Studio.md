# Remote Studio

**Status: experimental Phase 3 preview in v0.2.8.** Remote Studio lets a phone or tablet browser interact with FlipArt running on your Windows PC over a trusted local network. It does not require a separate mobile app or cloud account.

## Connect a device

1. Put the PC and phone/tablet on the same trusted local network.
2. Open Remote Studio using the monitor/tablet icon, the View menu or the customisable **Ctrl+Shift+R** binding.
3. Choose the PC's local Wi-Fi or Ethernet address.
4. Select **Start Sharing**.
5. Scan the QR code with the mobile device's camera.
6. If a certificate warning appears, compare the local address and certificate details/fingerprint with those displayed on the PC before proceeding. Do not accept an unrelated warning.
7. Enter the six-digit PIN shown in FlipArt.
8. On the PC, select **Return to Drawing**. Leave FlipArt in the foreground and the PC unlocked.

Windows Firewall must permit FlipArt on private networks. The application does not automatically configure the firewall or router forwarding.

## Work remotely

The preview supports touch, mouse and pen pointer input. It provides drawing, selection, panning and right-click modes, along with undo/redo, frame navigation, playback, scrolling and text entry.

Only one paired device can connect at a time. Sharing pauses automatically when FlipArt loses foreground focus. This pause is expected behaviour, not necessarily a connection failure.

## End a session

Open the green Remote Studio icon and choose **Stop Sharing**. Disconnection revokes the session and releases held pointer input. Each new sharing session uses a new port, temporary certificate and QR invitation token; use the newly displayed invitation when starting again.

## Preview limits

- The remote stream is limited to 1440 pixels in width and approximately 10 FPS. This is a remote-preview limit, not the project's animation FPS setting.
- Temporary certificates can trigger browser warnings; some browsers may refuse them.
- Guest Wi-Fi and client isolation can prevent device-to-PC connections.
- Internet remote access is not supported in this phase.
- Physical phone/tablet connectivity and real-world Wi-Fi acceptance testing were still outstanding in the release notes.

## Privacy and access

The documented connection uses local HTTPS and encrypted WebSocket communication, PIN attempt limits and single-device pairing. The pairing window is excluded from the remote stream, and no sharing listener starts automatically at application startup.

Treat the invitation and PIN as access information. Use the feature only on a trusted local network and stop sharing when finished. See [Troubleshooting](Troubleshooting) if pairing or input does not work.

Source: [v0.2.8 release notes](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8). These describe the developer's implementation and testing claims; this wiki does not independently certify security or device compatibility.

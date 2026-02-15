# AI Things

A collection of skills and tools for AI assistants.

## Skills

### VirtualBox Skill

Control and manage VirtualBox virtual machines directly from Clawdbot using the VBoxManage CLI.

**Features:**
- 🖥️ VM lifecycle management (start, stop, pause, reset)
- 📸 Snapshot creation and restoration
- 🔄 VM cloning and export/import
- 🌐 Network configuration (NAT, bridged, host-only, port forwarding)
- 📁 Shared folders management
- 📊 Performance monitoring and metrics
- 🔧 Guest control commands

**Installation:**
1. Copy the `virtualbox/` folder to your skills directory
2. Ensure VirtualBox is installed and `VBoxManage` is in PATH
3. Verify with: `VBoxManage --version`

**Requirements:**
- VirtualBox 6.0+
- VBoxManage CLI
- Appropriate permissions for VM management

## License

MIT License - See individual skill directories for details.

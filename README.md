# ZeroTrust-IoT

![Dashboard overview](docs/dashboard-overview.png)

This project uses Mininet and Open vSwitch to show a few basic network access rules for virtual IoT devices. It is a local lab, not a production gateway.

## Screenshots

### Dashboard
![Overview](docs/dashboard-overview.png)

### Device status
![Device monitoring](docs/device-monitoring.png)

### Access control
![Access control](docs/access-control.png)

### Security log
![Security log](docs/security-logs.png)

## Requirements

Use a Debian-based Linux system with Mininet and Open vSwitch. Windows is not supported for running the simulated network. Python 3, sudo access, and the packages in requirements.txt are also needed.

## Install

~~~bash
git clone https://github.com/zakaria-yousri/ZeroTrust-IoT.git
cd ZeroTrust-IoT
sudo apt update
sudo apt install -y mininet openvswitch-switch python3 python3-venv
sudo systemctl enable --now openvswitch-switch
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 setup_admin.py
~~~

Choose an admin password when asked. Do not commit local credentials.

Review scripts/setup_helpers.sh before running it. It installs helper commands and sudo rules for the lab.

## Run the lab

Use three terminals in the project folder.

Terminal 1:
~~~bash
sudo python3 network/iot_lab.py
~~~

Terminal 2:
~~~bash
sudo python3 network/monitor.py
~~~

Terminal 3:
~~~bash
source .venv/bin/activate
python3 dashboard/app.py
~~~

Open http://127.0.0.1:5000 and sign in with the account you created.

## Try the block rule

At the Mininet prompt, run camera ping -c 5 server. Block the camera in the dashboard and repeat the command. Then unblock it and try again.

## Limits

The devices are virtual. The monitor reads OpenFlow counters; it does not inspect packets. These examples do not prove device identity or protect a real network. Do not expose the Flask development server outside localhost.

Run the Python checks with ./.venv/bin/python -m unittest discover -s network -p 'test_*.py' -v.

See [Threat model](THREAT_MODEL.md) for more limits and [LICENSE](LICENSE) for reuse terms.
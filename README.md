# FTTH splitter ports

Web application to track the occupancy of FTTH splitter ports. Each main splitter has 8 sub-splitters (A to H), each with 8 customer ports.

Developed by Adel Sidi M'Hamed for the Fiber Optics Department of RIMATEL, Mauritania.

> **Internal tool: the source code is not published.** The screenshots were taken with fictitious data. The interface is in French.

## Overview

![Overview](captures/01-vue-ensemble.png)
*Key network figures and the port grid of a splitter: active, free, to be freed, not surveyed.*

![Editing a port](captures/02-port.png)
*Port record: status, customer, interface, ONT state, connection date and history.*

![Ports to free](captures/03-sous-splitters.png)
*Action lists: terminated ports to free, and sub-splitters where a new customer can be connected.*

## Features

- **Port grid** for each splitter, color-coded by status: active, free, terminated (to be freed), reserved, out of service, not surveyed.
- **Key figures**: active customers, free ports, terminated ports to free, saturated sub-splitters.
- **Action lists** for field teams: ports to free and sub-splitters with the most free ports.
- **Disconnected customers** flagged on their port: ONT Down, Dying gasp, Inactive.
- **Search** by customer, interface or splitter, and filter by cabinet.
- **Intervention log** signed with the name of the logged-in user.
- **Multi-user**: the page updates automatically when a colleague changes a port.
- Initial data imported from the Excel port survey file.

## Technologies

HTML, CSS and JavaScript interface. Python server (Flask) with a JSON API and an SQLite database, and accounts with hashed passwords.

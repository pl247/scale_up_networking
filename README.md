# Scale-Up Networking: an animated explainer

An interactive, single-page demo that shows **why AI clusters need a scale-up fabric**, and how GPU-to-GPU networking evolved from copying data through the CPU to 72 GPUs on one NVLink domain in an NVL72 rack.

It follows one layer of a model, split across GPUs, through each generation of hardware. For each step you can see the GPUs working, the data moving, and how long the GPUs sit waiting on the network.

![Summary of gains over time due to scale-up networking](images/summary.png)

## Running it

The whole demo is one file, `index.html`, with no build step and no install.

- **Locally:** download or clone the repo and open `index.html` in a browser (Chrome, Edge, Safari or Firefox).
- **Online:** if GitHub Pages is turned on for this repo, it runs at `https://pl247.github.io/scale_up_networking/`. To turn it on: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.

It works offline. If the web font can't load, it falls back to the system font.

## Controls

Each step opens on its picture and waits. Nothing plays until you start it, so you can talk over each step at your own pace.

| Key or action | What it does |
| --- | --- |
| **→**, **Page Down** or **click the picture** | Play the current step. Once it has played, go to the next step. |
| **Space** | Play the current step, or pause and resume it while it plays |
| **←** or **Page Up** | Go back one step |
| **R** | Replay the current step |
| **I** or the **ⓘ** button | Show or hide the details for this step (the facts and numbers behind it) |
| **Esc** | Close the details |
| **PL** button | Opens this repo |
| **Star on GitHub** button | Appears after the last step has played. Opens this repo so you can star it. |

Tips for presenting:

- Keep the details panel closed while presenting and open it when someone asks "why?" or "where does that number come from?".
- The bar at the bottom shows the time for one layer: **GPU working** and **Waiting on network**. A small marker shows the previous step's total, so the change is visible at a glance.
- If the demo is inside another page and the keys don't respond, click the picture once to give it focus.

## What it shows

The demo has 14 steps.

| # | Step | What changes | Time per layer |
| --- | --- | --- | --- |
| 1 | A model is a stack of layers | Each layer is a big table of weights. | |
| 2 | Split the table in two | Tensor parallelism: each GPU holds half of the weights. | |
| 3 | Each GPU computes half the answer | 40 µs of GPU math. The two 8 MB halves must be added together. | |
| 4 | Through the CPU | The halves are copied up over PCIe into CPU memory and back down: two slow trips. | 304 µs |
| 5 | GPUDirect peer-to-peer | GPUs copy straight to each other over PCIe: one trip. | 170 µs |
| 6 | NVL2: NVLink | A direct 2-way NVLink bridge, about 7x the PCIe slot. | 60 µs |
| 7 | NVL4: 4-way bridge | Twice the GPUs. Links are split three ways and adding takes two rounds. | 69 µs |
| 8 | NVL8: NVSwitch | HGX B300: 8 GPUs, 2 NVSwitch chips, any GPU to any GPU in one hop. | 58 µs |
| 9 | SHARP | The switch adds the partial results itself. | 51 µs |
| 10 | Before overlap | Math first, then send. | 51 µs |
| 11 | Overlap | Results are sent in chunks while the GPU is still computing. | 43 µs |
| 12 | NVL72 | 72 GPUs, 18 NVSwitch chips, one hop across the rack. | 51 µs |
| 13 | Summary | Every step side by side. | |
| 14 | Scale-up and scale-out | Two NVL72 racks (144 GPUs) on a rail-optimized, two-plane Ethernet backend. | |

![NVL8: eight GPUs and two NVSwitch chips](images/nvl8.png)

The story it tells:

1. **Splitting a model across GPUs creates network traffic inside every layer.** Each GPU only computes part of the answer, and the parts must be added up before the next layer can start. While that happens, the GPUs wait.
2. **Moving the CPU and PCIe out of the way** cuts the waiting the most: from 264 µs to 20 µs per layer.
3. **Growing the domain** (NVL4, NVL8, NVL72) allows bigger models for about the same wait, because the fabric keeps getting wider and smarter. NVSwitch gives every GPU one hop to every other, and SHARP does the adding inside the switch.
4. **Software overlap helps, but only on a fast fabric.** It can only hide traffic that is faster than the math.
5. **Scale-up and scale-out do different jobs.** NVLink carries traffic inside every layer, all the time, at 7.2 Tb/s per GPU inside the rack. The Ethernet scale-out network carries less frequent traffic between racks (gradient sync once per step, pipeline hand-offs, data and checkpoints) at 800 Gb/s per GPU.

![Scale-up inside the rack, scale-out between racks](images/scale-out.png)

## The numbers

The timings come from a simple model built for this demo. They are illustrative, not measurements.

- **GPU math:** 40 µs per layer, the same in every step. As GPUs are added, the model grows with them, so each GPU always does the same amount of math. That way the only thing that changes is the network. (In practice newer GPUs also compute faster, which makes the network matter even more.)
- **Partial result:** 8 MB per GPU = 4,096 tokens × 1,024 numbers per token × 2 bytes (16-bit). With this way of splitting a layer, each GPU's partial result is the full size of the layer's output, so it stays 8 MB however many GPUs share the layer.
- **Link speeds, each way per GPU:**
  - PCIe Gen5 x16: about 0.5 Tb/s (63 GB/s)
  - NVLink 4 (H200 NVL bridge): 3.6 Tb/s
  - NVLink 5 (B300 and GB300): 7.2 Tb/s
  - ConnectX-8 scale-out: 800 Gb/s
- **Network time** is the data moved divided by the link speed, plus a small fixed start-up delay for each exchange. A ring all-reduce over N GPUs moves 2(N−1)/N times each GPU's data. With SHARP, each GPU sends its data once and the switch returns the sum.

Real numbers depend on the model, batch size, precision, software versions and topology. The trends hold, but the exact figures will differ.

## Hardware shown

- **NVL2:** H200 NVL with a 2-way NVLink bridge (supported in Cisco UCS X580p)
- **NVL4:** H200 NVL with a 4-way NVLink bridge
- **NVL8:** HGX B300, 8 GPUs and 2 NVSwitch chips
- **NVL72:** GB300 NVL72, 18 compute trays and 9 NVLink switch trays (18 NVSwitch chips)
- **Scale-out:** the 144-GPU GB300 NVL72 reference design. Per GPU, a ConnectX-8 at 800 Gb/s (2 × 400G, one port to each plane). Rail-optimized backend with 8 leaf and 4 spine Nexus 9164E switches. The frontend, storage and management networks are listed in the step's details but not drawn.

## Feedback

Corrections and ideas are welcome. Please open an issue or a pull request. If you find the demo useful, a ⭐ helps others find it.

## License

[Apache License 2.0](LICENSE)

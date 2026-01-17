# Revised History of Smartphones/personal computing

# Revised History of Smartphones/personal computing

# Reverse Chronological History of Smartphones/Personal Computing (2025-1950)

## 2023-2025: Incremental - On-Device AI and Edge Computing Optimization

**What happened:** Smartphone manufacturers integrated specialized AI accelerators and optimized large language models to run locally on devices, achieving GPT-3-class performance without cloud connectivity. Apple's A17 Pro featured a 16-core Neural Engine with 35 TOPS INT8 performance and Qualcomm's Snapdragon 8 Gen 3 featured a Hexagon NPU that was 98% faster than its predecessor, enabling real-time translation, advanced computational photography, and local AI assistants; the Snapdragon 8 Gen 3 could process up to 10 trillion parameters directly on the SoC and supported multimodal generative AI models including LLM, LVM and ASR.

**What this enabled:** Smartphones became capable of sophisticated AI reasoning tasks without privacy concerns or latency from cloud processing.

**What was required:** Transformer architectures (introduced June 2017), efficient quantization techniques including INT4 support, 3nm chip manufacturing (TSMC N3B for A17 Pro) and 4nm processes (for Snapdragon 8 Gen 3), and sufficient mobile battery technology to power intensive neural processing.

**Time period:** 2023-2025

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Sequential dependencies in refining quantization algorithms and optimizing power consumption limited compression; each generation of AI accelerator design required measuring real-world performance before next iteration.

---

## 2020-2022: Infrastructure - 5G Network Global Deployment

**What happened:** Telecom carriers deployed 5G networks across major markets globally, with millimeter wave and sub-6 GHz implementations providing 1-10 Gbps speeds and sub-10ms latency. By end of 2021, 176 mobile operators had launched commercial 5G services across 70 countries; 5G subscriptions reached 690 million globally by Q2 2022 and were projected to reach 1 billion later in 2022, with 218 communications service providers having launched commercial 5G services and 24 having launched 5G standalone (SA) networks by that time. CSPs invested heavily in 5G network infrastructure with projected capital expenditure of $527 billion from 2022-2025, representing the largest round of spending the telecoms industry had ever gone through, bringing networks to non-standalone 5G (with standalone 5G requiring significantly less infrastructure investment and more IT spending).

**What this enabled:** High-bandwidth, low-latency wireless connectivity made cloud gaming, AR applications, and real-time collaborative work on mobile devices practical.

**What was required:** 5G standards finalized in 3GPP Release 15 (2016-2019 "5G Phase 1" focused on eMBB) and Release 16 (2017-2020 "5G Phase 2" focused on mMTC and URLLC), massive MIMO antenna technology, mmWave spectrum allocation by regulatory bodies, deployment of 5G standalone (SA) networks, and modems like Qualcomm's Snapdragon X75 capable of 10 Gbps downloads and 3.5 Gbps uploads.

**Time period:** 2020-2022

**Category:** Infrastructure

**Adequately funded:** UNDERFUNDED - Could have compressed by 1+ years with accelerated deployment

**Reasons for inadequate funding:**
- Carriers prioritized profitability over rapid deployment speed, leading to slower-than-possible rollout timelines during 2020-2022, despite projected $527 billion in capital expenditure on 5G from 2022-2025.
- Small cell infrastructure deployment should have received an additional $100B globally to enable faster urban coverage beyond the actual deployment pace.
- With $100B additional funding, deployment could have compressed from 3 years to under 2 years through 3x more simultaneous installation crews.
- Urban network densification for 5G required seven times more fiber miles than similar sized LTE deployments due to small cells and increased mesh of millimeter wave base stations for full coverage propagation.
- Funding would have enabled mass-parallel installation across cities rather than sequential market-by-market rollout that dominated 2020-2022.
- Political resistance to tower installations could have been overcome faster with better-funded community engagement and aesthetic integration programs during this period.
- Diminishing returns were moderate: 3x funding would have enabled roughly 1.5-2x faster deployment through parallelization of geographically independent installations.

---

## 2017-2019: Breakthrough - Transformer Architecture and Attention Mechanisms

**What happened:** Vaswani et al. published "Attention Is All You Need" in June 2017, introducing the Transformer architecture that replaced recurrent neural networks with self-attention mechanisms and enabled massive parallelization of training. This led to GPT (June 2018), BERT (October 2018), GPT-2 (February 2019 with 1.5 billion parameters achieving state-of-the-art results on seven language modeling tasks in zero-shot setting), RoBERTa (July 2019), and T5 (late 2019), demonstrating unprecedented language understanding capabilities.

**What this enabled:** Large language models that would eventually power on-device AI assistants and cloud-based intelligence services on smartphones.

**What was required:** Deep learning frameworks (TensorFlow, PyTorch), GPU computing infrastructure, prior work on attention mechanisms in neural machine translation including Shaw et al.'s relative position encodings (March 2018), the deep learning revolution that began with AlexNet (2012), and Long Short-Term Memory (LSTM) recurrent neural network architecture developed by S. Hochreiter and J. Schmidhuber in 1997.

**Time period:** 2017-2019

**Category:** Breakthrough

**Adequately funded:** UNDERFUNDED - Could have compressed by 8+ months with more parallel exploration

**Reasons for inadequate funding:**
- Academic incentives prioritized publishable incremental improvements over risky architectural innovations, slowing exploration of attention-only architectures during 2017-2019.
- Systematic exploration of architectural variations (number of layers, attention heads, positional encodings) should have received $50M for massively parallel hyperparameter search.
- With $50M additional funding, 10-20 research teams could have explored the architectural space in parallel rather than sequential publication-driven exploration.
- Timeline could have compressed from 2.5 years to under 2 years through parallel testing of architectural variants that were instead explored sequentially.
- Funding would have enabled immediate large-scale experimentation after the June 2017 paper rather than the gradual scaling that occurred through 2018-2019.
- Diminishing returns were low-to-moderate for architectural exploration: the hypothesis space was large and discrete, making parallel exploration effective during this period.

---

## 2016: Incremental - Neural Network Optimization for Mobile Devices

**What happened:** Google introduced MobileNets, using depthwise separable convolutions to reduce computational requirements by 8-9x while maintaining accuracy, making deep learning practical on smartphone hardware. Apple simultaneously deployed their first Neural Engine in the A11 Bionic chip, demonstrating dedicated hardware for on-device machine learning inference.

**What this enabled:** Real-time image recognition, computational photography, and AI features running locally on smartphones without cloud dependence.

**What was required:** Proven deep learning architectures (ResNet won ILSVRC 2015, VGG from 2014, GoogLeNet from 2014), understanding of convolution efficiency tradeoffs, and mobile chip design capabilities.

**Time period:** 2016

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Optimization work had sequential dependencies where each efficiency technique required empirical validation before next refinement; limited parallelization potential.

---

## 2012-2015: Breakthrough - Deep Learning Revolution for Computer Vision

**What happened:** AlexNet, developed by Alex Krizhevsky, Ilya Sutskever, and Geoffrey Hinton, won ImageNet Large Scale Visual Recognition Challenge (ILSVRC) 2012 with 15.3% error rate (vs 26.2% for second place), using GPU-trained deep convolutional neural networks and demonstrating that deep learning could dramatically outperform hand-engineered features. This triggered massive investment and research into deep learning, with Google, Facebook, Microsoft, and others hiring hundreds of AI researchers and deploying CNNs across products by 2015. ZFNet (an extension of AlexNet) won ILSVRC 2013, followed by GoogLeNet and VGG in 2014, and ResNet in 2015. GANs were invented by Ian Goodfellow in 2014, and Deep Reinforcement Learning began with Google DeepMind's work on Atari games using convolutional neural networks (V. Mnih, K. Kavukcuoglu, D. Silver et al., 2013), leading to the Deep Q-Network for artificial agents published in Nature in 2015 (V. Mnih et al.).

**What this enabled:** Computer vision capabilities in smartphone cameras (face detection, scene recognition, image enhancement) and voice assistants powered by deep learning, following the acoustic modeling breakthroughs in speech recognition (Hinton et al., 2012).

**What was required:** GPU computing (CUDA), large labeled datasets (ImageNet with 1M+ images), backpropagation algorithms, ReLU activation function (proposed 2010), sufficient computing power to train networks with millions of parameters, and prior work including H. Lee et al.'s convolutional deep belief networks for unsupervised learning of hierarchical representations (2011).

**Time period:** 2012-2015

**Category:** Breakthrough

**Adequately funded:** UNDERFUNDED - Could have compressed by 12+ months with broader exploration

**Reasons for inadequate funding:**
- Before AlexNet's dramatic 2012 demonstration, deep learning research was unfashionable and underfunded, with most computer vision funding going to hand-engineered approaches during 2012-2013.
- Systematic exploration of architectural variations (depth, convolution sizes, activation functions, regularization) should have received $200M for parallel research programs during 2012-2015.
- With $200M additional funding, 50+ research groups could have explored the architectural space in parallel rather than the sequential, publication-driven exploration that dominated.
- Timeline could have compressed from 4 years to under 3 years through massively parallel testing of network architectures that were instead explored sequentially as papers built on prior papers.
- Industry adoption could have accelerated with better-funded open-source implementations and pre-trained models rather than the gradual 2013-2015 diffusion.
- Diminishing returns were low for architectural exploration during 2012-2015: the hypothesis space was vast, and parallel teams could have tested distinct architectural innovations simultaneously.

---

## 2009-2011: Infrastructure - 4G LTE Network Deployment

**What happened:** Mobile carriers globally deployed 4G LTE networks based on 3GPP Release 8 standards (finalized December 2008) using OFDMA and MIMO technologies, with TeliaSonera launching the world's first commercial LTE services in Stockholm and Oslo in December 2009, Verizon launching commercial LTE in the US in late 2010, and rapid worldwide expansion through 2011, providing 5-12 Mbps typical speeds and 50-100 Mbps peak speeds. This represented a 10x improvement over 3G speeds and enabled new mobile applications, laying the foundation for what would become the dominant mobile technology with 4G subscriptions reaching approximately 5 billion (60% of all mobile subscriptions) by Q2 2022. The ITU-R approved LTE-Advanced and WirelessMAN-Advanced as the two global 4G standards in October 2010, with 3GPP freezing Release 10 (first version of LTE-Advanced with carrier aggregation) in March 2011. This period also saw H. Lee, R. Grosse, R. Ranganath, and A. Ng introduce the convolutional deep belief network in 2009, an architecture for scalable unsupervised learning.

**What this enabled:** High-bandwidth mobile applications including HD video streaming, video calls, cloud storage synchronization, and rich web applications on smartphones.

**What was required:** LTE standards (3GPP Release 8), LTE-Advanced specifications (Release 10), OFDMA and MIMO technologies, spectrum reallocation from 2G/3G, and compatible chipsets from Qualcomm and others.

**Time period:** 2009-2011

**Category:** Infrastructure

**Adequately funded:** ADEQUATELY FUNDED - Network deployment faced regulatory and physical infrastructure constraints that limited deployment speed regardless of funding; spectrum allocation required lengthy regulatory processes.

---

## 2007-2008: Breakthrough - iPhone and Multi-Touch Capacitive Interface

**What happened:** Apple announced the iPhone on January 9, 2007, and released it on June 29, 2007, introducing the first successful mass-market smartphone with a capacitive multi-touch screen, eliminating physical keyboards and styluses. The device combined a mobile phone, iPod, and internet communicator with an intuitive direct manipulation interface, selling 1 million units in 74 days and catalyzing the modern smartphone era that would reach 75% of mobile connections by 2021. The original iPhone used Samsung's S5L8900 SoC with an ARM1176JZF-S core running at 412 MHz, 128MB of RAM, up to 16GB of storage, and an integrated PowerVR MBX Lite 3D graphics processor. In 2007, Apple demonstrated a revolutionary battery management approach with a non-removable rechargeable battery designed to last the life of the phone, setting the benchmark for battery management systems in smartphones for the next decade. The ITU-R released technical requirements for 4G systems under the name IMT-Advanced in 2008, setting the stage for future LTE deployment.

**What this enabled:** The smartphone form factor and interaction paradigm that would dominate the next two decades, plus the app ecosystem business model.

**What was required:** Capacitive touch screen technology, ARM mobile processors with sufficient performance (specifically ARM1176JZF-S), mobile-optimized Unix (Darwin/iOS), lithium-ion batteries with adequate energy density, and mass manufacturing capabilities.

**Time period:** 2007-2008

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Integration challenges required sequential problem-solving where each issue (touch responsiveness, battery life, antenna design) revealed itself only after prior issues were resolved; highly serial dependencies.

---

## 2006: Incremental - Deep Neural Network Training Breakthrough

**What happened:** Geoffrey Hinton, S. Osindero, and Y. Teh developed a fast learning algorithm for deep belief networks (DBNs), demonstrating that networks with many hidden layers could be effectively trained and applying them to image and pattern recognition. This breakthrough overcame the vanishing gradient problem that had limited neural networks to shallow architectures since the limitations shown by Minsky and Papert (1969) and documented by S. Hochreiter in 1998 for recurrent neural networks.

**What this enabled:** The foundation for the deep learning revolution that would begin with AlexNet in 2012 and eventually power AI capabilities in smartphones.

**What was required:** Backpropagation algorithm (applied to convolutional neural networks by Y. LeCun et al. in 1989 for handwritten digit recognition), understanding of unsupervised pre-training, autoencoders (introduced by G. E. Hinton and R. S. Zemel in 1994 for image categorization), sufficient computing power for experimentation, and decades of neural network research following the "AI winter" after 1969.

**Time period:** 2006

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Theoretical breakthrough required concentrated research effort; architectural insights didn't benefit from massive parallelization.

---

## 2004-2005: Breakthrough - ARM Architecture Optimization for Mobile Performance and 3G Evolution

**What happened:** ARM Holdings developed the ARM11 (announced April 2002, commercially deployed 2004-2005) and Cortex-A8 (announced October 2005) processor architectures, achieving 2-3x performance improvements over previous generations while maintaining low power consumption under 0.5W. ARM Cortex-A8 implemented the Thumb-2 instruction set with 16-bit encodings requiring less external memory, NEON SIMD technology for multimedia, and AMBA bus interfaces with 64-128 bit data buses. These architectures powered the emerging smartphone market and would be used in devices like the original iPhone (ARM1176JZF-S in 2007). During this same period, 3GPP initiated the Long-Term Evolution (LTE) study item in 2004, and AT&T launched the first commercial EDGE network (2.75G) in the USA in 2003, while 3GPP finalized High Speed Uplink Packet Access (HSUPA) specifications in Release 6 in December 2004. The IEEE 802.16e specification for mobile WiMAX was proposed as a 3G standard in 2005.

**What this enabled:** Smartphones with desktop-class capabilities including full web browsing, media playback, and complex applications running on battery power, while network evolution toward 4G began.

**What was required:** Prior ARM architecture generations (ARM7TDMI, ARM9, ARM10T), advances in processor design tools, semiconductor manufacturing at 90nm and 65nm process nodes, AMBA 2.0 specification (May 1999) with Advanced High Performance Bus (AHB), and 3G network deployment (launched by Verizon Wireless in 2002 and NTT DoCoMo's FOMA in October 2001).

**Time period:** 2004-2005

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Processor architecture development faced sequential dependencies in design validation, fabrication testing, and power optimization that required multiple design cycles; limited parallelization.

---

## 2001-2003: Infrastructure - Mobile Operating Systems Foundation and 3G Network Launch

**What happened:** Symbian OS became the dominant smartphone operating system, powering Nokia, Ericsson, and Motorola devices with over 80% market share by 2002 (Ericsson R380 launched November 2000, Nokia 9210 Communicator launched June 2001), while Microsoft released Windows Mobile (Pocket PC 2000, 2002). These provided multitasking, TCP/IP networking, and third-party application support on mobile devices, with typical devices featuring 32-64MB RAM. Simultaneously, Apple released the first iPod on October 23, 2001, using PortalPlayer's PP5002 system-on-chip with dual 90 MHz ARM7TDMI cores and 32MB memory, and Nintendo released the Game Boy Advance on March 21, 2001, with a 16.8 MHz ARM7TDMI core, demonstrating ARM's dominance in portable computing. By end of 2003, lithium-ion batteries had replaced nickel metal hydride as the dominant battery type in mobile phones, enabling more demanding smartphone operating systems. NTT DoCoMo in Japan launched the world's first commercial 3G network (FOMA, based on WCDMA) in October 2001, followed by Verizon Wireless launching the first 3G network in the United States in 2002. 3GPP introduced High Speed Downlink Packet Access (HSDPA) in Release 5 in March 2002 as a significant evolution of WCDMA. The BlackBerry 5810 launched in April 2002 using an ARM7EJ-S core to run a J2ME-based operating system.

**What this enabled:** The software foundation for smartphones as computing platforms rather than just communication devices, plus demonstration of ARM chips in successful consumer portable devices and first commercial 3G data services.

**What was required:** Prior mobile OS work (EPOC, Windows CE), ARM7TDMI processor availability (established by 1997), ARM9 processors (ARM9E announced May 1999), sufficient device memory (32-64MB RAM), understanding of mobile-specific design constraints, lithium-ion battery technology, and 3G standards finalized in IMT-2000 (officially approved by ITU-R in May 2000).

**Time period:** 2001-2003

**Category:** Infrastructure

**Adequately funded:** UNDERFUNDED - Could have compressed by 8+ months with better developer tools

**Reasons for inadequate funding:**
- Mobile OS development during 2001-2003 was fragmented across competing standards, with insufficient investment in common developer tools and APIs.
- Unified development platforms and better debugging tools should have received an additional $100M to accelerate third-party application development during this period.
- With $100M additional funding, professional IDE development and comprehensive SDK documentation could have been completed 8-12 months faster through dedicated tooling teams.
- Timeline compression would have come from parallel development of OS features and developer tools rather than the sequential approach that dominated 2001-2003.
- Better-funded developer relations programs could have built the application ecosystem 8+ months faster, accelerating smartphone utility and adoption during this critical period.
- Diminishing returns were low-to-moderate: tooling development could be effectively parallelized across different functionality areas (debugging, UI design, API documentation).

---

## 1999-2000: Incremental - 3G Standards Finalization (IMT-2000) and ARM9 Architecture

**What happened:** The International Telecommunication Union (ITU) finalized the IMT-2000 (International Mobile Telecommunications-2000) 3G standards, with the ITU-R officially approving the IMT-2000 recommendation (M.1457) in May 2000, establishing specifications for WCDMA and CDMA2000. These standards defined requirements for 144 Kbps data rate for mobile users, 384 Kbps for pedestrian users, and 2 Mbps for indoor users, establishing the technical foundation for third-generation cellular networks that would launch commercially in subsequent years. The Third-Generation Partner Project 2 (3GPP2) started developing EV-DO as a 3G evolution of CDMA2000 in 1999, and the 3rd Generation Partnership Project (3GPP) was launched in December 1998 to standardize the Universal Mobile Telecommunications System (UMTS). ARM announced the ARM9E core in May 1999, adding the ARMv5TE instruction set and a fast multiplier, and introduced the AMBA 2.0 specification in May 1999. Texas Instruments announced the Open Media Application Platform (OMAP) in May 1999, combining a 130 MHz ARM9 core with a TMS320C55x DSP core. NTT DoCoMo in Japan launched i-mode in 1999, one of the world's earliest mobile internet services, on its 2G PDC network. ARM processor shipments reached 182 million units in 1999 and exceeded 400 million units in 2000, demonstrating explosive growth.

**What this enabled:** Standardized third-generation mobile networks that would provide multimedia services, improved voice quality, higher data throughput, and better Quality of Service compared to 2G systems, plus ARM processor architectures that would power early smartphones.

**What was required:** Prior 2G GSM/GPRS experience, CDMA technology development, spectrum allocation planning, international coordination among telecommunications standards bodies, 3GPP formation in 1998, ARM7TDMI architecture (1997), and ARM10T preview (October 1998).

**Time period:** 1999-2000

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Standards development required international consensus-building and technical validation that could not be meaningfully accelerated through additional funding; diplomatic and technical processes had inherent sequential dependencies.

---

## 1998: Breakthrough - Convolutional Neural Networks for Document Recognition and ARM7TDMI Ecosystem Maturation

**What happened:** Yann LeCun and collaborators refined gradient-based learning with backpropagation applied to Convolutional Neural Networks (CNNs) for document analysis, culminating in LeNet-5 (1998) which successfully read handwritten digits for check processing. This work demonstrated that CNNs could achieve practical commercial performance in pattern recognition tasks, building on prior applications including S. Lawrence, C. Giles, A. C. Tsoi, and A. Back's use of CNNs for face recognition in 1997. Simultaneously, the ARM ecosystem matured significantly: ARM Holdings, plc held its IPO on the London Stock Exchange and NASDAQ on April 17, 1998; Qualcomm licensed the ARM7TDMI core in July 1998 for its MSM3000 single-chip CDMA baseband solution; ARM previewed the ARM10T core in October 1998; HP switched its Jornada handheld PCs from Hitachi SuperH processors to Intel StrongARM SA-1100 in October 1998; and total shipments of ARM processors reached 51 million units in 1998.

**What this enabled:** Practical commercial applications of neural networks and the CNN architecture that would become dominant in computer vision after AlexNet (2012), plus ARM's establishment as the dominant architecture for mobile and embedded computing.

**What was required:** Backpropagation algorithm (applied to handwritten digit recognition by Y. LeCun et al. in 1989), prior work on Neocognitron hierarchical neural networks by Kunihiko Fukushima (1988), sufficient computing power for training, large datasets of labeled handwritten digits, foundational research from Hubel & Wiesel's 1962 work on the mammalian visual system, ARM7TDMI architecture (1997), VLSI Technology's VWS22100 OneC GSM platform (November 1997), and growing demand for mobile processors.

**Time period:** 1998

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - CNN refinement required iterative experimentation where architectural choices had to be validated empirically; sequential learning dominated. ARM ecosystem growth followed natural market adoption dynamics.

---

## 1997: Incremental - 2.5G and 2.75G Standards Development and LSTM Networks

**What happened:** 3GPP recommendations for GSM Phase 2+ were frozen in 1997, incorporating packet-switched data support via General Packet Radio Service (GPRS), known as 2.5G. The European Telecommunications Standards Institute (ETSI) developed Enhanced Data Rates for GSM Evolution (EDGE) in 1997, a 2.75G standard, as an enhancement to GPRS, enabling faster data transmission over existing GSM infrastructure. Simultaneously, S. Hochreiter and J. Schmidhuber developed the Long Short-Term Memory (LSTM) recurrent neural network architecture in 1997, which would become foundational for sequence processing and eventually enable speech recognition and natural language understanding in smartphones. VLSI Technology made available its VWS22100 OneC GSM platform in November 1997, a single-chip baseband part based on an ARM7TDMI core and an OakDSPCore, demonstrating the ARM7TDMI's dominance in mobile baseband processors.

**What this enabled:** Enhanced data capabilities on 2G networks that bridged the gap to 3G, enabling early mobile internet services and data applications, plus recurrent neural network architectures that could handle long-term dependencies in sequential data, and the integration of ARM cores into mobile phone baseband processors.

**What was required:** GSM network deployment experience, understanding of packet-switched networking, compatibility with existing 2G infrastructure, prior recurrent neural network research, and ARM7TDMI processor architecture.

**Time period:** 1997

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Standards evolution required careful validation of backward compatibility with existing GSM infrastructure; sequential testing dominated.

---

## 1995-1996: Breakthrough - Lithium-Ion Battery Commercialization for Portable Electronics and Nokia 9000 Communicator

**What happened:** Lithium-ion battery technology, first commercialized by Sony in 1991, reached cost and performance levels enabling mass-market portable computing by the mid-1990s. During the 1990s, demand for lithium in rechargeable batteries grew at 15% per annum as new battery technologies enabled cordless and portable devices (power tools, mobile phones, laptop computers, PDAs, digital cameras). Energy density improvements and cost reductions made practical mobile phones, laptops, and later smartphones economically viable, with lithium-ion batteries in widespread use in mobile telephones, digital cameras, and other appliances by the early 2000s. By 1995, on-cell battery condition indicators (fuel gauges) were introduced for consumer cells by Energizer, and Duracell with Intel developed the Smart Battery system specification with its associated SMBus as an industry standard, enabling intelligent battery management. The Telecommunications Industry Association (TIA) and Electronic Industries Alliance (EIA) approved IS-95 (cdmaOne) as a 2G digital cellular standard in the USA in 1995. The Nokia 9000 Communicator launched in August 1996, using an Intel 386EX processor running the GEOS operating system, representing an early smartphone-like device.

**What this enabled:** Portable computing devices that could operate for full days without external power, essential for mobile phones and eventually smartphones, plus intelligent battery management systems and early demonstration of converged phone/computer devices.

**What was required:** Lithium cobalt oxide cathode materials, carbonaceous anode materials, stable electrolyte formulations, manufacturing processes for safe, reliable cells, microcontroller technology for battery management, and portable processor technology (Intel 386EX).

**Time period:** 1995-1996

**Category:** Breakthrough

**Adequately funded:** UNDERFUNDED - Could have compressed by 10+ months through accelerated manufacturing scale-up

**Reasons for inadequate funding:**
- Manufacturing capacity expansion during 1995-1996 was limited by conservative capital allocation from battery manufacturers uncertain about demand growth rates.
- Additional manufacturing facilities and production line optimization should have received $500M to accelerate the cost-reduction curve during this period.
- With $500M additional investment, manufacturing capacity could have scaled 2 years faster, bringing cost-competitive lithium-ion batteries to mass market by late 1995 instead of late 1990s.
- Funding would have enabled parallel construction of multiple manufacturing facilities in 1995-1996 rather than the sequential, demand-following expansion that occurred.
- Faster manufacturing scale-up would have accelerated the learning curve and cost reductions through higher production volumes during 1995-1998.
- Diminishing returns were low-to-moderate: manufacturing facilities could be built in parallel at different sites, and process optimization could proceed simultaneously across multiple lines.

---

## 1993-1994: Infrastructure - ARM Processor Architecture Refinement and 2G Digital Cellular Deployment

**What happened:** ARM6 (1993) and ARM7 (ARM7TDMI developed 1993-1995) processor architectures were developed and licensed to multiple manufacturers, establishing ARM as the standard for low-power embedded processors. The ARM7TDMI became ubiquitous in mobile phones, PDAs, and embedded systems, with its 0.06 MIPS/MHz efficiency and sub-0.1W power consumption at 0.8μm and 0.6μm process nodes. Simultaneously, Bellcore's patent on Plastic Lithium Ion (PLI) technology was granted in 1994, enabling solid polymer electrolyte lithium cells and making possible the introduction of pouch cell form factors in 1995, which would become important for space-constrained mobile devices. Digital Advanced Mobile Phone System (D-AMPS), also known as IS-54, was commercially deployed in the USA in 1993 as an American 2G digital standard. IBM launched the Simon in November 1993, a precursor to the smartphone with an X86-compatible Vadem VG320 processor running embedded MS-DOS.

**What this enabled:** Energy-efficient processors that made battery-powered mobile computing devices practical for extended use, plus flexible battery form factors for compact device designs, digital cellular voice services, and early demonstration of smartphone concepts.

**What was required:** Original ARM architecture (ARM2, ARM3), RISC design principles, understanding of power optimization techniques, VLSI manufacturing at 0.8μm and 0.6μm process nodes, polymer electrolyte chemistry research, 2G digital standards development, and portable processor technology.

**Time period:** 1993-1994

**Category:** Infrastructure

**Adequately funded:** ADEQUATELY FUNDED - Architecture refinement required iterative silicon validation where each stepping revealed new optimization opportunities; sequential dependencies dominated.

---

## 1991-1992: Breakthrough - GSM Digital Cellular Network Standardization and Deployment

**What happened:** The Global System for Mobile Communications (GSM) standard was finalized in 1989-1990, and first commercial networks launched with Radiolinja in Finland on July 1, 1991, being the world's first operational GSM network, followed by rapid expansion across Europe in 1992, establishing digital cellular telephony with international roaming capabilities. GSM used TDMA (Time Division Multiple Access) technology, digital encryption, and provided data services alongside voice, laying the foundation for the mobile ecosystem; by Q2 2022, GSM/EDGE subscriptions (legacy 2G) still accounted for hundreds of millions of connections globally despite being in long-term decline. Simultaneously, carbon nanotubes (Buckytubes) were discovered by Japanese electron microscopist Sumio Iijima in 1991, which would later prove important for battery electrode materials with their high surface area (~1000 m²/g) and excellent electrical conductivity.

**What this enabled:** Digital mobile voice and data communication infrastructure that would eventually support smartphones and mobile internet, transitioning from analog 1G systems.

**What was required:** Digital signal processing chips with sufficient performance, time-division multiple access technology, spectrum allocation by governments, and international standardization agreements.

**Time period:** 1991-1992

**Category:** Breakthrough

**Adequately funded:** UNDERFUNDED - Could have compressed by 12+ months with accelerated infrastructure deployment

**Reasons for inadequate funding:**
- European telecom carriers during 1991-1992 deployed GSM infrastructure conservatively due to uncertainty about consumer adoption and competing analog systems.
- Network buildout should have received an additional $2B across Europe to accelerate base station deployment and achieve critical coverage mass faster.
- With $2B additional funding, network deployment could have compressed from 2+ years to under 1.5 years through parallel installation teams across countries.
- Funding would have enabled simultaneous multi-country rollout in 1991 rather than the sequential market-entry approach that dominated.
- Faster deployment would have accelerated network effects and handset adoption, creating virtuous cycle 12+ months earlier than historical timeline.
- Diminishing returns were low: base station installation across geographic areas could proceed in parallel, limited only by available installation crews and equipment manufacturing capacity.

---

## 1990: Incremental - NiMH Battery Commercialization and Lithium Secondary Cell Introduction

**What happened:** Commercialization of the NiMH battery was achieved in 1990 after a relatively short development period of only four years, helped by the fact that new NiMH cells could be manufactured using the same equipment that had been used for NiCad cells. The same year saw the first volume introduction of lithium secondary cells for consumer applications after more than 10 years of development, enabling portable electronics with higher energy density than previous rechargeable battery technologies.

**What this enabled:** Higher energy density rechargeable batteries for portable electronics, bridging the gap between NiCad and the lithium-ion batteries that would follow in 1991, and establishing manufacturing infrastructure that would accelerate lithium battery production.

**What was required:** Prior NiCad manufacturing infrastructure, understanding of metal hydride electrode materials, lithium cell safety mechanisms, and consumer electronics demand for longer-lasting portable power.

**Time period:** 1990

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Battery commercialization required sequential safety validation and manufacturing scale-up where each production batch revealed process refinements needed before mass production.

---

## 1985-1989: Breakthrough - ARM Architecture (Acorn RISC Machine) and Neural Network Revival

**What happened:** Acorn Computers developed the ARM (Acorn RISC Machine) processor architecture for the Acorn Archimedes desktop computer, with first silicon arriving in April 1985, achieving remarkable efficiency with the ARM2 using only 25,000 transistors (later ARM1 had 27,000) yet delivering 4-7 MIPS at 8 MHz while consuming less than 1W, fabricated on a 3-micrometer process. Simultaneously, the backpropagation algorithm was published by Geoffrey Hinton et al. in 1985, revitalizing the field of neural networks after the decline following Minsky and Papert's "Perceptrons" (1969). Germany commercially launched its C-450 (C-Netz) 1G analog cellular system in 1985. Y. LeCun et al. applied backpropagation gradient descent networks to handwritten digit recognition in 1989, demonstrating practical applications of the newly revitalized neural network approach.

**What this enabled:** The processor architecture that would dominate smartphones and mobile devices for the next four decades due to its exceptional power efficiency, plus the neural network training methods that would eventually enable AI on mobile devices.

**What was required:** RISC design principles from Berkeley and Stanford research, VLSI design tools, experience with the BBC Micro, access to 3μm CMOS manufacturing, prior neural network research including the Hopfield Network (1982) which introduced the concept of Recurrent Neural Networks (RNNs), and analog cellular deployment experience.

**Time period:** 1985-1989

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Small team design approach was optimal for architectural coherence; adding more designers would have created communication overhead and design inconsistency without meaningful speedup.

---

## 1982-1984: Infrastructure - CMOS Process Maturation and GSM Standards Initiation

**What happened:** CMOS (Complementary Metal-Oxide-Semiconductor) manufacturing processes matured from 3μm to 1.5μm feature sizes, with yields and costs improving dramatically, making CMOS the dominant technology for microprocessors and logic circuits. Power consumption per gate dropped 10x compared to NMOS, enabling battery-powered computing devices. The European Conference of Postal and Telecommunications Administrations (CEPT) established the Groupe Special Mobile (GSM) working group in 1982 to create a common digital cellular standard. Motorola released the DynaTAC 8000X in 1983, the first commercial handheld cell phone.

**What this enabled:** Low-power integrated circuits essential for mobile computing devices that could operate on battery power for extended periods, and the standardization process that would lead to 2G digital cellular.

**What was required:** Understanding of CMOS physics, photolithography equipment for smaller features, clean room manufacturing techniques, prior NMOS fabrication experience, and analog cellular network experience from 1G deployments.

**Time period:** 1982-1984

**Category:** Infrastructure

**Adequately funded:** ADEQUATELY FUNDED - Process development required sequential learning cycles where each process generation had to be manufactured and tested before next refinement; inherently serial.

---

## 1979-1983: Incremental - First Cellular Network Deployment (NMT and AMPS)

**What happened:** Japan's Nippon Telegraph and Telephone (NTT) opened the world's first commercial cellular network based on the Mobile Cellular System (MCS) standard in December 1979. Nordic Mobile Telephone (NMT) launched in 1981 across Norway and Sweden as the first cellular network to support international roaming, while Advanced Mobile Phone System (AMPS) began commercial deployment in Chicago by Ameritech in October 1983. These analog cellular systems used FDMA (Frequency Division Multiple Access) and enabled mobile voice communication with automatic handoff between cells, operating in the 800-900 MHz frequency range with 30 KHz channel capacity.

**What this enabled:** Mobile telephony infrastructure that would eventually evolve into the networks supporting smartphones.

**What was required:** Frequency modulation techniques, transistorized radio equipment, computerized switching systems for handoff, spectrum allocation by regulatory bodies, and the hexagonal cellular geometry concept presented by AT&T Bell Laboratories in 1947.

**Time period:** 1979-1983

**Category:** Incremental

**Adequately funded:** UNDERFUNDED - Could have compressed by 12+ months with accelerated regulatory approval

**Reasons for inadequate funding:**
- Regulatory agencies during 1979-1983 were understaffed and slow to process spectrum allocation and licensing applications for cellular systems.
- FCC and Nordic regulatory bodies should have received $50M additional funding to hire specialized staff and accelerate technical review of cellular proposals.
- With additional regulatory resources, spectrum allocation and licensing processes could have compressed from 2+ years to under 1 year, enabling 1980 commercial launch instead of 1981-1983.
- Funding would have enabled parallel processing of technical submissions and faster resolution of interference studies that delayed approvals during this period.
- Infrastructure deployment was ready to proceed faster but was bottlenecked by regulatory timeline, making this the critical path during 1979-1983.
- Diminishing returns were very low for regulatory processing: adding more qualified staff would have directly accelerated application review with minimal coordination overhead.

---

## 1975-1978: Breakthrough - Microprocessor Performance Scaling (8-bit to 16-bit)

**What happened:** Intel released the 8080 (1974), then 8085 (1976), and finally the 8086 (1978), progressing from 8-bit to 16-bit architectures and scaling from 2 MHz to 5-10 MHz clock speeds. These processors demonstrated that microprocessors could achieve performance sufficient for serious computing applications, not just embedded control.

**What this enabled:** Processors powerful enough for personal computers and eventually portable computing devices with meaningful functionality.

**What was required:** Microprocessor design experience from 4004 and 8008, improved fabrication processes (6μm to 3μm), design automation tools, and understanding of instruction set architectures.

**Time period:** 1975-1978

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Microprocessor design required sequential validation where each generation revealed architectural bottlenecks for the next; limited parallelization potential in architectural exploration.

---

## 1971-1974: Infrastructure - Microprocessor Refinement and Commercialization

**What happened:** Following the Intel 4004 (1971), the 8008 (1972) and 8080 (1974) demonstrated rapid improvement in microprocessor capability, with the 8080 achieving 2 MHz operation and sufficient performance for terminals and early computers. Multiple companies (Motorola, MOS Technology, Zilog) entered the microprocessor market, driving competition and cost reduction. Finland launched its first commercial mobile telephone network, Autoradiopuhelin (ARP), in 1971, and Sweden and Denmark introduced the manual mobile system called Mobile Telephony System D (MTD) in 1971. Martin Cooper of Motorola demonstrated the world's first handheld cell phone call in New York City on April 3, 1973.

**What this enabled:** Commercially viable microprocessors that could serve as the foundation for personal computers and embedded systems, plus early demonstrations of portable cellular telephony.

**What was required:** Proof-of-concept microprocessor (4004), semiconductor manufacturing at 10μm and 6μm nodes, growing market for programmable logic to justify investment, and transistorized radio technology.

**Time period:** 1971-1974

**Category:** Infrastructure

**Adequately funded:** ADEQUATELY FUNDED - Microprocessor development required iterative design cycles with silicon validation; sequential dependencies in identifying bottlenecks limited parallelization.

---

## 1970: Incremental - Intel 4004 Microprocessor

**What happened:** Intel released the 4004 in November 1971, the first commercial microprocessor, integrating a complete CPU on a single chip with 2,300 transistors fabricated at 10μm, running at 740 kHz. Designed for the Busicom calculator by Federico Faggin, Ted Hoff, and Stan Mazor, it demonstrated that complex logic functions could be implemented on single integrated circuits, creating a new category of programmable computing devices.

**What this enabled:** Single-chip programmable processors that would eventually enable personal computers and mobile computing devices.

**What was required:** Silicon-gate MOS technology, sufficient integration density to fit CPU logic on one die, prior integrated circuit design experience, and manufacturing capability for complex integrated circuits.

**Time period:** 1970

**Category:** Incremental

**Adequately funded:** ADEQUATELY FUNDED - Small specialized team achieved breakthrough through concentrated effort; architectural innovation didn't benefit from massive parallelization.

---

## 1968-1969: Breakthrough - ARPANET and Packet Switching Networks

**What happened:** ARPA funded development of ARPANET, the first operational packet-switching network, with first node installed at UCLA in September 1969 and four-node network operational by December 1969 (UCLA, Stanford Research Institute, UC Santa Barbara, and University of Utah). This demonstrated that packet switching could work reliably for computer networking and established protocols that would evolve into TCP/IP.

**What this enabled:** The networking protocols and architectures that would eventually enable internet connectivity on smartphones.

**What was required:** Packet switching theory from Paul Baran and Donald Davies, minicomputer technology (Honeywell 516 IMPs), reliable telecommunications lines, and ARPA funding for experimental network research.

**Time period:** 1968-1969

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Network deployment required sequential learning about packet switching behavior; each node installation revealed protocol refinements needed before scaling.

---

## 1965-1967: Infrastructure - Integrated Circuit Scaling and Moore's Law Demonstration

**What happened:** Gordon Moore published his observation (1965) that transistor density was doubling approximately every year (later revised to every two years), and semiconductor manufacturers demonstrated this trend through 1965-1967, scaling from 30-50 transistors per chip to over 1,000 transistors per chip. This established the economic and technical pathway for exponential computing improvement. Japan deployed its Advanced Mobile Telephone System (AMTS) in 1965, and the Soviet Union's "Alta" mobile telephone system became fully operational in 1965. Norway opened the Offentlig Landmobil Telefoni (OLT) mobile network in 1966.

**What this enabled:** The predictable scaling trajectory that would enable increasingly powerful processors for personal computers and eventually smartphones, plus early mobile telephone systems.

**What was required:** Planar fabrication process invented by Jean Hoerni, photolithography techniques for smaller features, understanding of MOS physics, sufficient market demand to justify manufacturing investment, and transistorized radio technology.

**Time period:** 1965-1967

**Category:** Infrastructure

**Adequately funded:** UNDERFUNDED - Could have compressed by 8+ months with more aggressive process development

**Reasons for inadequate funding:**
- Semiconductor manufacturers during 1965-1967 were conservative about investing in next-generation process development due to uncertainty about demand for higher integration.
- Advanced lithography development and process refinement should have received an additional $100M across the industry to accelerate scaling during this period.
- With $100M additional funding, process development could have compressed from 2.5 years to under 2 years through parallel exploration of lithography techniques and device physics.
- Funding would have enabled simultaneous development of multiple process generations rather than sequential development that dominated 1965-1967.
- Faster scaling demonstration would have accelerated industry confidence in Moore's Law trajectory and triggered earlier investment in computing applications.
- Diminishing returns were low-to-moderate: different process approaches (photolithography vs electron beam, different materials) could be explored in parallel during this period.

---

## 1963-1964: Breakthrough - MOS Transistor Refinement and Improved Mobile Telephone Service

**What happened:** Fairchild and RCA refined MOS (Metal-Oxide-Semiconductor) transistor manufacturing processes, achieving reliable production and demonstrating advantages over bipolar transistors for logic circuits: higher density, lower power, and simpler fabrication. MOS transistors proved suitable for complex integrated circuits including memory and logic. Improved Mobile Telephone Service (IMTS) was rolled out in the USA in 1964, featuring direct dialing and full-duplex transmission, representing a significant improvement over earlier mobile telephone systems.

**What this enabled:** The transistor technology that would enable high-density integrated circuits and eventually microprocessors, plus improved mobile telephony capabilities.

**What was required:** Understanding of MOS physics, gate oxide fabrication techniques, contamination control in manufacturing, prior transistor fabrication experience, experience from earlier mobile telephone systems, and foundational research from Hubel & Wiesel's 1962 work on the mammalian visual system that would later inform the development of convolutional neural networks.

**Time period:** 1963-1964

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Manufacturing refinement required iterative problem-solving where each yield issue revealed itself only through production experience; serial learning process.

---

## 1959-1962: Incremental - Planar Process and Integrated Circuit Manufacturing

**What happened:** Jean Hoerni invented the planar process (1959) at Fairchild, and Robert Noyce demonstrated the first integrated circuit using the planar process (1959-1960), enabling reliable manufacturing of multiple transistors on a single silicon substrate. By 1962, Fairchild and Texas Instruments were manufacturing integrated circuits commercially, with circuits containing 10-20 transistors.

**What this enabled:** Practical integrated circuit manufacturing that would scale to millions and billions of transistors per chip.

**What was required:** Silicon purification techniques, photolithography for patterning, oxide passivation understanding, and diffusion furnaces for doping.

**Time period:** 1959-1962

**Category:** Incremental

**Adequately funded:** UNDERFUNDED - Could have compressed by 12+ months with better manufacturing investment

**Reasons for inadequate funding:**
- Early IC manufacturers during 1959-1962 faced severe capital constraints and struggled to invest in manufacturing capacity while technology was still unproven.
- Manufacturing facility expansion and process equipment should have received an additional $200M to accelerate production scale-up during this critical period.
- With $200M additional funding, manufacturing learning curve could have compressed from 3.5 years to under 2.5 years through parallel facility construction and faster equipment iteration.
- Funding would have enabled multiple manufacturing lines running in parallel to accelerate yield learning rather than sequential, cautious capacity expansion.
- Faster manufacturing scale-up would have reduced IC costs earlier, accelerating adoption in computers and electronics during 1960-1962.
- Diminishing returns were low-to-moderate: manufacturing facilities could be built in parallel at different sites, and process learning could be shared across multiple production lines.

---

## 1958: Infrastructure - Integrated Circuit Invention and Perceptron Convergence

**What happened:** Jack Kilby at Texas Instruments demonstrated the first integrated circuit in September 1958, integrating multiple transistors and passive components on a single germanium substrate, while Robert Noyce at Fairchild independently invented a silicon-based integrated circuit with interconnections in 1959. Simultaneously, Frank Rosenblatt showed that the perceptron learning procedure would converge if the data was linearly separable, providing theoretical foundation for neural network training.

**What this enabled:** The foundation for all modern computing devices by enabling complex electronic circuits on single chips that would scale to microprocessors and system-on-chip designs, plus early theoretical foundations for machine learning that would eventually power smartphone AI.

**What was required:** Planar transistor technology, understanding of semiconductor physics, photolithography techniques, vacuum deposition for metal interconnects, and prior neural network concepts from McCulloch and Pitts (1943) showing that networks of artificial neurons can construct a Turing machine.

**Time period:** 1958

**Category:** Infrastructure

**Adequately funded:** ADEQUATELY FUNDED - Breakthrough achieved by individual inventors through focused effort; architectural innovation didn't require massive parallel exploration.

---

## 1954-1957: Breakthrough - Silicon Transistor Commercialization

**What happened:** Texas Instruments (Gordon Teal) produced the first commercial silicon transistors in 1954, demonstrating superior performance to germanium at high temperatures. By 1957, silicon transistors dominated new designs, with manufacturing yields improving from under 10% to over 50%, and costs dropping below $1 per unit, with the Regency TR-1 transistor radio demonstrating commercial viability.

**What this enabled:** Reliable, temperature-stable transistors that could be manufactured at scale for commercial electronics and eventually integrated circuits.

**What was required:** Czochralski process for silicon crystal growth, junction formation techniques, understanding of silicon dopants, and manufacturing process control.

**Time period:** 1954-1957

**Category:** Breakthrough

**Adequately funded:** ADEQUATELY FUNDED - Silicon manufacturing required iterative yield improvement where each production run revealed new contamination sources; sequential learning dominated.

---

## 1952-1953: Incremental - Transistor Manufacturing and Early Commercialization

**What happened:** Following the 1947 transistor invention at Bell Labs by John Bardeen, Walter Brattain, and William Shockley, Western Electric began manufacturing junction transistors in 1951, and by 1953 transistor radios (Regency TR-1) demonstrated commercial viability. Manufacturing processes were refined from point-contact to junction transistors, with production scaling from dozens to thousands per month, though costs remained at $10-20 per transistor. West Germany launched its first-generation mobile telephone network, referred to as A-Netz, in 1952.

**What this enabled:** Solid-state electronics that would eventually replace vacuum tubes and enable compact, low-power computing devices, plus early pre-cellular mobile telephony.

**What was required:** Point-contact transistor invention (1947), understanding of semiconductor physics, germanium purification techniques, manufacturing infrastructure from vacuum tube experience, and radio frequency technology.

**Time period:** 1952-1953

**Category:** Incremental

**Adequately funded:** UNDERFUNDED - Could have compressed by 15+ months with aggressive manufacturing scale-up

**Reasons for inadequate funding:**
- Bell Labs and Western Electric during 1952-1953 treated transistor manufacturing conservatively, viewing it as experimental rather than strategic, limiting capital investment in production capacity.
- Manufacturing facility expansion should have received an additional $50M (1950s dollars, ~$500M in 2023 dollars) to accelerate production learning and cost reduction.
- With $50M additional funding, manufacturing scale-up could have compressed from 4 years to under 2.5 years through parallel production lines and faster equipment iteration.
- Funding would have enabled simultaneous exploration of junction formation techniques (grown junction, alloy junction, diffusion) rather than sequential development that dominated 1952-1953.
- Faster cost reduction through manufacturing scale would have accelerated transistor adoption in electronics by 15+ months, enabling earlier development of transistorized computers.
- Diminishing returns were low: manufacturing processes could be developed in parallel across different facilities, and process improvements (purification, junction formation, packaging) were largely independent.

---

## 1950-1951: Infrastructure - Early Mobile Telephone Systems

**What happened:** Building on the first Mobile Telephone Service (MTS) launched by Motorola and the Bell System in 1946, and the world's first mobile call demonstrated by the Bell System in St. Louis on June 17, 1946, mobile telephone technology continued to evolve in the early 1950s. These early systems used analog radio transmission and required operator assistance for call routing, operating primarily in vehicles due to equipment size and power requirements. The hexagonal geometry cellular concept had been presented by William R. Young and Douglas H. Ring at AT&T Bell Laboratories in 1947, establishing theoretical foundations for future cellular systems.

**What this enabled:** Pre-cellular mobile voice communication that demonstrated market demand for mobile telephony and established technical foundations for cellular networks.

**What was required:** Vacuum tube technology, FM radio transmission techniques, telephone switching infrastructure, spectrum allocation by regulatory bodies, and vehicle-mounted power systems.

**Time period:** 1950-1951

**Category:** Infrastructure

**Adequately funded:** ADEQUATELY FUNDED - Early mobile telephone systems faced fundamental technical constraints from vacuum tube technology and required sequential learning about radio propagation and interference management; funding was appropriate for exploratory phase.

---
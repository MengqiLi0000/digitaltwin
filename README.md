# Digital Twin Resources Repository

This repository serves as a curated, comprehensive list of essential resources for working with **Digital Twin** technology, spanning major platforms, key open-source frameworks, industry standards, specialized datasets, and foundational literature.

---

## Core Tools and Platforms

A detailed list of prominent commercial and open-source platforms used for building, managing, and visualizing Digital Twins.

* **Azure Digital Twins (ADT):** Microsoft's platform for creating comprehensive models of real-world environments and integrating them with Azure services.
    * [Learn more about Azure Digital Twins](https://azure.microsoft.com/en-us/products/digital-twins/)
    * **Digital Twin Definition Language (DTDL):** The JSON-LD-based language used by ADT to define models.
* **AWS IoT TwinMaker:** Amazon Web Services' solution for creating virtual representations of physical devices, equipment, and processes, with a focus on 3D visualization.
    * [AWS IoT TwinMaker](https://aws.amazon.com/iot-twinmaker/)
    * [AWS Industrial Digital Twin Guidance Sample](https://github.com/aws-solutions-library-samples/guidance-for-industrial-digital-twin-on-aws)
* **Eclipse Ditto:** An **open-source framework** that helps build and manage digital twins of devices connected to the internet, part of the Eclipse IoT initiative.
    * [Eclipse Ditto Project (GitHub)](https://github.com/eclipse-ditto/ditto)
* **NVIDIA Omniverse:** A scalable, multi-GPU simulation and collaboration platform for 3D workflows, heavily used for industrial and robotics digital twins.
    * [NVIDIA Omniverse Enterprise](https://www.nvidia.com/en-us/omniverse/enterprise/)
* **GE Predix Platform:** An Industrial IoT platform from General Electric, often used for creating digital twins of industrial assets.
    * [GE Predix](https://www.ge.com/digital/predix)
* **White Label Digital Twin Framework (WLDT):** An open-source Java-based framework to easily create flexible and scalable Digital Twins for IoT applications.
    * [White Label Digital Twin Framework (GitHub)](https://github.com/wldt)

---

## Standards and Interoperability

Key standards and frameworks essential for ensuring interoperability and a consistent representation of assets across different systems.

* **Asset Administration Shell (AAS):** An open-source standard for the **digital representation of assets** in the context of Industry 4.0, promoted by the Industrial Digital Twin Association (IDTA).
    * [Industrial Digital Twin Association (IDTA) - AAS](https://industrialdigitaltwin.org/en/)
    * [FA³ST - Fraunhofer AAS Tools (GitHub)](https://github.com/FraunhoferIOSB/FA3ST)
* **Digital Twin Consortium (DTC):** An organization driving the adoption and standardization of digital twin technology.
    * [DTC Website](https://www.digitaltwinconsortium.org/)
    * [DTC Open-Source Repository](https://www.digitaltwinconsortium.org/initiatives/open-source/)
* **OPC UA:** A key Industrial Interoperability standard often used for real-time data connectivity in Industrial Digital Twins.
* **WillowTwin DTDL Ontology:** An open-source DTDL ontology specifically for buildings and real estate applications.
    * [WillowTwin Ontology (GitHub)](https://github.com/WillowTwin/willow-dtdl-models)
* **IndustryFusion Process Data Twin:** A semantic data-driven architecture built on JSON-LD/NGSI-LD and Kubernetes for manufacturing digitalization.
    * [IndustryFusion Digital Twin (GitHub)](https://github.com/IndustryFusion/DigitalTwin)

---

## Simulation and Modeling Tools

Software libraries and engines used to build the complex computational models that form the "brain" of a digital twin.

* **Python Libraries for Modeling:**
    * **CoFMPy:** A Python library for rapid prototyping of digital twins through the **co-simulation of Functional Mock-up Units (FMUs)**.
    * **vedo:** A Python module for scientific analysis and **3D data visualization**.
    * **CadQuery / SolidPython:** Pythonic CAD scripting libraries for creating 3D parametric models.
* **Hybrid Modeling Frameworks:**
    * [Hybrid Digital Twin in Python (Battery Example)](https://github.com/Javihaus/Digital-Twin-in-python): Demonstrates a combination of physics-based and machine learning models for battery degradation.
* **Game Engines for Visualization & Interaction (HMI):**
    * **Unity 3D:** Widely used for creating high-fidelity, real-time 3D visualizations and HMI interfaces.
    * **Unreal Engine:** Excellent for photorealistic visualization and industrial simulation.

---

## Specialized Domains and Applications

Examples and resources for Digital Twins in specific industries.

* **Cardiac Digital Twins:** Focuses on simulating and predicting individualized responses of the human heart.
    * [Awesome Cardiac Digital Twins (GitHub)](https://github.com/lileitech/Awesome-Cardiac-Digital-Twins)
    * **openCARP:** An open-access cardiac electrophysiology simulator.
* **Smart City/Infrastructure:**
    * [Flood Resilience Digital Twin (FReDT)](https://github.com/GeospatialResearch/Digital-Twins): An open-source project to model and predict the impact of flood events on physical assets using open geospatial data.
* **Robotics/Automotive:**
    * **AutoDRIVE:** An Integrated Cyber-Physical Ecosystem for Autonomous Driving Research and Education.
    * **Real-Twin:** A tool for creating high-fidelity digital twins for simulating connected and automated vehicles (from ORNL).

---

## Educational Resources and Research

Academic papers, conferences, and courses to explore the theoretical foundations and latest developments.

* **Key Publications & Concepts:**
    * **Digital Shadow:** A common term used to describe a digital twin that only receives data from the physical asset, but cannot send control commands.
    * **Digital Twin: Fundamentals and Applications:** A reference book from the Digital Twin Consortium.
* **Conferences/Workshops:**
    * **AI4DT&CP:** Workshop on Artificial Intelligence for Digital Twin and Cyber-Physical Systems.
    * **IEEE International Conference on Digital Twin**
* **Courses & Lectures:**
    * **Coursera:** Courses like "Digital Twins and the Automotive Industry" and "Mastering Digital Twins."
    * **CanopyLAB:** Future Technologies Series: Demystifying Digital Twin.

---

## License and Contributing

### License

This list is provided under the **MIT License**. See the `LICENSE` file for more details.

### Contributing

We welcome contributions! Please refer to the following guidelines:

1.  **Fork** the repository.
2.  Create a new branch: `git checkout -b feature/your-feature-name`.
3.  Add your new resource to the relevant section, following the existing format.
4.  Commit your changes: `git commit -m 'Add new resource: [Resource Name]'`.
5.  Push to the branch: `git push origin feature/your-feature-name`.
6.  Submit a **Pull Request**.

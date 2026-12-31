# Juan José Jiménez Catalán

**Medical Imaging Specialist | Quantitative Imaging & Radiomics | Clinical Applications**

I specialise in CT, ultrasound, optical imaging and nuclear medicine. At the Vall d’Hebron Institute of Oncology (VHIO), I supported preclinical imaging workflows from acquisition and reconstruction to segmentation, quantitative analysis and radiomics. I helped validate imaging protocols, troubleshoot equipment and software, and trained more than 130 researchers, technicians and students.

For a preclinical histotripsy project at VHIO, I acquired ultrasound images, operated the histotripsy system and analysed images before and after interventions.

## Featured projects

1. **[Segment Histograms for 3D Slicer](https://github.com/juanjosejimenezcatalan-boop/segment-histograms)**: I built a module that compares intensity distributions across masks using shared bins and exports counts and percentages to CSV. The [product case study](https://github.com/juanjosejimenezcatalan-boop/segment-histograms/blob/main/docs/product-case-study.md) explains how I defined acceptance criteria, weighed design trade-offs and verified the results with synthetic data and a public chest CT scan. [68-second demo](https://github.com/juanjosejimenezcatalan-boop/segment-histograms/blob/main/docs/Segment-Histograms-demo-EN.mp4) · [Release and installation](https://github.com/juanjosejimenezcatalan-boop/segment-histograms/releases/tag/v0.3.0).
2. **[PACS / DICOM Lab](https://github.com/juanjosejimenezcatalan-boop/pacs-dicom-lab)**: Local Orthanc and OHIF environment with DICOMweb integration, persistent storage and documented incident recovery. Includes a synthetic CT integrity experiment comparing incoming and archived DICOM instances to detect changes in pixel values, spatial geometry and HU calibration. [CT integrity demo](https://github.com/juanjosejimenezcatalan-boop/pacs-dicom-lab/tree/main/ct-integrity) · [Incident and recovery](https://github.com/juanjosejimenezcatalan-boop/pacs-dicom-lab/blob/main/docs/incident-recovery.md)
3. **[HL7-to-DICOM Modality Worklist Lab](https://github.com/juanjosejimenezcatalan-boop/hl7-to-dicom-mwl-lab)**: Convert a synthetic radiology order into an Orthanc worklist entry and verify retrieval from a simulated CT modality.

## More hands-on labs

- [DICOM Connectivity & Routing](https://github.com/juanjosejimenezcatalan-boop/dicom-connectivity-lab): Verify connectivity and image transfer between two Orthanc nodes.
- [HL7 Radiology Workflow](https://github.com/juanjosejimenezcatalan-boop/hl7-radiology-workflow-lab): Validate synthetic radiology messages and inspect acknowledgements over MLLP.
- [SaaS Support Lab](https://github.com/juanjosejimenezcatalan-boop/saas-support-lab): Reproduce and document support incidents in a fictional imaging portal using Python, SQL, REST and Postman.

These portfolio projects use synthetic or public de-identified data. The interoperability and SaaS projects are local labs, not production deployments. The tools are not validated for clinical use.

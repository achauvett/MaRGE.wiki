**Adding .h5 recording to other sequences than RARE and GRE3D:**


***


**Files to modify:**

1. **Seq:** The sequence code in question (add a new method).
2. **Controller:** The `convert` method in the `controller_toolbar_post.py` file (add an `elif` statement). 

***
_**SEQ file : **_

**Example:** I want to add the ISMRMRD recording option to the SEQ_EXAMPLE sequence.

1. In the controller folder, modify the `seq_example.py` file (replace with the name of your sequence).
   - **Add the following libraries:**
   ```python
   from datetime import date
   from datetime import datetime
   import ismrmrd
   import ismrmrd.xsd
   import datetime
   import ctypes
   import matplotlib
   matplotlib.use('TkAgg')
   import matplotlib.pyplot as plt
   import xml.etree.ElementTree as ET
   from scipy.io import loadmat
   ```

   - **Add to the initialization:**
   ```python
   self.acq = ismrmrd.Acquisition()
   self.img = ismrmrd.Image()
   self.header = ismrmrd.xsd.ismrmrdHeader()
   ```

   - **In the `sequenceRun` method:** Retrieve the matrix containing the k-space data you want to save in the ISMRMRD file.
     - **Specific to each sequence:** For the RARE sequence, retrieve the `dataFull` matrix before averaging; for GRE3D, retrieve `data_full` before averaging; for the SEQ_EXAMPLE sequence, it will depend on the existing code.
     - **How to find where to retrieve the matrix?** In the `sequenceRun` method, the matrix containing the raw k-space data before averaging should be recorded. This matrix is of size `nScans*nSlices*(nReadout+2*addRdPoints)` and will be named `dataFull`, `data_full`, or other variants.
     - **How to retrieve the matrix?**
       - Example: If the matrix is named `dataFull`, retrieve it with the following line of code just before averaging:
       ```python
       self.dataFullmat = dataFull
       ```

   - **In the `sequenceAnalysis` method:** Call the `save_ismrmrd()` method after the existing call to `saveRawData()`:
   ```python
   # Save results
   self.saveRawData()
   self.save_ismrmrd()  # Line to add
   ```

   - **Create the `save_ismrmrd` method:**

     **Global structure of the method:** Example based on the RARE sequence code

     1. **Initialization and configuration of file names:**
     ```python
     directory_rmd = self.directory_rmd
     name = datetime.datetime.now()
     name_string = name.strftime("%Y.%m.%d.%H.%M.%S.%f")[:-3]
     self.mapVals['name_string'] = name_string
     if hasattr(self, 'raw_data_name'):
         file_name = "%s.%s" % (self.raw_data_name, name_string)
     else:
         self.raw_data_name = self.mapVals['seqName']
         file_name = "%s.%s" % (self.mapVals['seqName'], name_string)

     path = "%s/%s.h5" % (directory_rmd, file_name)
     ```

     **Description:** Generates a unique file name based on the current date and time.

     **Adaptation:** This part can remain the same for all sequences.

     2. **Creation of the ISMRMRD dataset:**
     ```python
     dset = ismrmrd.Dataset(path, '/dataset', True)  # Create the dataset
     ```

     **Description:** Initializes an ISMRMRD dataset to store the data.

     **Adaptation:** This part can remain the same for all sequences.

     3. **Configuration of dimensions and sequence parameters.**
       
     ```python
     nScans = self.mapVals['nScans']
     nPoints = np.array(self.mapVals['nPoints'])
     etl = self.mapVals['etl']
     nRD = self.nPoints[0]
     nPH = self.nPoints[1]
     nSL = self.nPoints[2]
     ind = self.getIndex(self.etl, nPH, self.sweepMode)
     nRep = (nPH // etl) * nSL
     bw = self.mapVals['bw']
     ```

     **Description:** Retrieves the necessary dimensions and parameters for the current sequence.

     **Adaptation:** Adjust this section according to the specific dimensions and parameters of your sequence (eg : etl and ind don't exist in GRE3D seq)

     4. **Definition of axis directions:**
     ```python
     axesOrientation = self.axesOrientation
     axesOrientation_list = axesOrientation.tolist()

     read_dir = [0, 0, 0]
     phase_dir = [0, 0, 0]
     slice_dir = [0, 0, 0]

     read_dir[axesOrientation_list.index(0)] = 1
     phase_dir[axesOrientation_list.index(1)] = 1
     slice_dir[axesOrientation_list.index(2)] = 1
     ```

     **Description:** Configures the read, phase, and slice axis directions.

     **Adaptation:** This part can remain the same for all sequences.

     5. **Configuration of experimental conditions and acquisition system:**
     ```python
     # Experimental Conditions field
     exp = ismrmrd.xsd.experimentalConditionsType()
     magneticFieldStrength = hw.larmorFreq * 1e6 / hw.gammaB
     exp.H1resonanceFrequency_Hz = hw.larmorFreq

     self.header.experimentalConditions = exp

     # Acquisition System Information field
     sys = ismrmrd.xsd.acquisitionSystemInformationType()
     sys.receiverChannels = 1
     self.header.acquisitionSystemInformation = sys
     ```

     **Description:** Configures the experimental conditions and acquisition system information.

     **Adaptation:** Adapt the values according to the specific experimental conditions and acquisition system used.

     6. **Configuration of encoding (if necessary):**
     ```python
     # Encoding field can be filled if needed
     encoding = ismrmrd.xsd.encodingType()
     encoding.trajectory = ismrmrd.xsd.trajectoryType.CARTESIAN

     # # encoded and recon spaces
     # efov = ismrmrd.xsd.fieldOfViewMm()
     # efov.x =
     # efov.y =
     # efov.z =

     # rfov = ismrmrd.xsd.fieldOfViewMm()
     # rfov.x =
     # rfov.y =
     # rfov.z =

     # ematrix = ismrmrd.xsd.matrixSizeType()
     # rmatrix = ismrmrd.xsd.matrixSizeType()

     # ematrix.x =
     # ematrix.y =
     # ematrix.z =
     # rmatrix.x =
     # rmatrix.y =
     # rmatrix.z =

     # espace = ismrmrd.xsd.encodingSpaceType()
     # espace.matrixSize = ematrix
     # espace.fieldOfView_mm = efov
     # rspace = ismrmrd.xsd.encodingSpaceType()
     # rspace.matrixSize = rmatrix
     # rspace.fieldOfView_mm = rfov

     # encoding.encodedSpace = espace
     # encoding.reconSpace = rspace

     # Encoding limits field can be filled if needed

     # limits = ismrmrd.xsd.encodingLimitsType()
     # limits1 = ismrmrd.xsd.limitType()
     # limits1.minimum =
     # limits1.center =
     # limits1.maximum =
     # limits.kspace_encoding_step_1 = limits1

     # limits_rep = ismrmrd.xsd.limitType()
     # limits_rep.minimum =
     # limits_rep.center =
     # limits_rep.maximum =
     # limits.repetition = limits_rep

     # limits_rest = ismrmrd.xsd.limitType()
     # limits_rest.minimum =
     # limits_rest.center =
     # limits_rest.maximum =
     # limits.kspace_encoding_step_0 =
     # limits.slice =
     # limits.average =
     # limits.contrast =
     # limits.kspaceEncodingStep2 =
     # limits.phase =
     # limits.segment =
     # limits.set =

     # encoding.encodingLimits = limits
     # self.header.encoding.append(encoding)
     ```

     **Description:** Configures the encoding parameters for the sequence.

     **Adaptation:** Uncomment and configure this part according to your sequence specifications.

     7. **Writing the header to the dataset:**
     ```python
     dset.write_xml_header(self.header.toXML())  # Write the header to the dataset
     ```

     **Description:** Writes the XML header to the ISMRMRD dataset.

     **Adaptation:** This part can remain the same for all sequences.

     8. **Processing and adding acquisitions:**
     ```python
     new_data = np.zeros((nPH * nSL * nScans, nRD + 2 * self.addRdPoints))
     new_data = np.reshape(self.dataFullmat, (nScans, nSL, nPH, nRD + 2 * self.addRdPoints))

     counter = 0
     for scan in range(nScans):
         for slice_idx in range(nSL):
             for phase_idx in range(nPH):

                 line = new_data[scan, slice_idx, phase_idx, :]
                 line2d = np.reshape(line, (1, nRD + 2 * self.addRdPoints))
                 acq = ismrmrd.Acquisition.from_array(line2d, None)

                 index_in_repetition = phase_idx % etl
                 current_repetition = (phase_idx // etl) + (slice_idx * (nPH // etl))

                 acq.clearAllFlags()

                 if index_in_repetition == 0:
                     acq.setFlag(ismrmrd.ACQ_FIRST_IN_CONTRAST)
                 elif index_in_repetition == etl - 1:
                     acq.setFlag(ismrmrd.ACQ_LAST_IN_CONTRAST)

                 if ind[phase_idx] == 0:  # because RARE follows ind order
                     acq.setFlag(ismrmrd.ACQ_FIRST_IN_PHASE)
                 elif ind[phase_idx] == nPH - 1:
                     acq.setFlag(ismrmrd.ACQ_LAST_IN_PHASE)

                 if slice_idx == 0:
                     acq.setFlag(ismrmrd.ACQ_FIRST_IN_SLICE)
                 elif slice_idx == nSL - 1:
                     acq.setFlag(ismrmrd.ACQ_LAST_IN_SLICE)

                 acq.idx.kspace_encode_step_1 = np.uint16(phase_idx)
                 acq.idx.slice = np.uint16(slice_idx)
                 acq.idx.repetition = np.uint16(current_repetition)

                 counter += 1
                 dset.append_acquisition(acq)
     ```

     **Description:** Processes and adds each acquisition to the dataset. One acquisition per phase is stored in the dataset `dset`. If there are `nScans`, `nSlices`, `nPhases`, and `nReadout`, there will be `nScans * nSlices * nPhases` `acq` objects stored in the dataset, each with flags and information tailored to the current phase.

     **Adaptation:** Adjust this section to handle the specific indices and flags for your sequence. The phase, slice, repetition indices, and acquisition flags may vary depending on the sequence.

     **Example:** The RARE sequence records its data according to the `ind` index, while the GRE3D sequence does not. Therefore, it's essential to understand how the data is stored in order to save the information correctly for subsequent reconstruction.

     9. **Adding the images**

     ```python
     image = self.mapVals['image3D']
     image_reshaped = np.reshape(image, (nSL, nPH, nRD))

     for slice_idx in range(nSL):  # image3d does not have scan dimension
         image_slice = image_reshaped[slice_idx, :, :]
         img = ismrmrd.Image.from_array(image_slice)
    
         img.field_of_view = (ctypes.c_float * 3)(*(self.fov) * 10)  # mm
         img.position = (ctypes.c_float * 3)(*self.dfov)
         img.sample_time_us = 1 / bw
         img.image_type = 5  # COMPLEX
         # img.data_type = 8  ## COMPLEX FLOAT
    
         img.read_dir = (ctypes.c_float * 3)(*read_dir)
         img.phase_dir = (ctypes.c_float * 3)(*phase_dir)
         img.slice_dir = (ctypes.c_float * 3)(*slice_dir)
    
         dset.append_image(f"image_raw", img)  # Append the image to the dataset
     ```

     **Description:** Processes and adds image data to the dataset. One `img` object per slice is stored in the `dset` dataset. If there are `nScans`, `nSlices`, `nPhases`, and `nReadout`, there will be `nSlices` `img` objects stored in the dataset, each with flags and information tailored to the current phase.

     **Adaptation:** This section can remain the same for all sequences as the image3D is used.

     10. **Closing the dataset**

     ```python
     dset.close()
     ```

     **Description:** Closes the dataset after adding all `acq` and `img` objects.

     **Adaptation:** This section can remain the same for all sequences.

***
_**CONTROLLER file :**_

To add support for the new sequence and use the post-processing buttons, you need to modify the `convert` method in the `controller_toolbar_post.py` file by adding an `elif` statement for the new sequence. You can follow the existing code structure and refer to the explanations provided earlier.


This modification ensures that the new sequence is properly recognized and processed by the controller.

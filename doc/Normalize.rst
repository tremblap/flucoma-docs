:digest: Normalize a FluidDataSet or FluidDataSeries
:species: data
:sc-categories: FluidManipulation
:sc-related: 
:see-also: Standardize, RobustScale, DataSet
:description: Normalize a :fluid-obj:`DataSet`, a :fluid-obj:`DataSeries`, or a single point of data according to learnt minimum and maximum values.

:control min:

   Minimum output value, default 0

:control max:

   Maximum output value, default 1

:control axis:

   What the minimum and maximum are measured over. The default, 0 (Column), gives every column (feature) its own minimum and maximum, so each one is scaled to fill the output range independently. A value of 1 (All) uses a single minimum and a single maximum taken across every column, so the columns are scaled together and keep their sizes relative to one another. For a :fluid-obj:`DataSeries`, the frames of all of its series are pooled together before the minimum and maximum are measured. The setting is used when fitting, and does not need to be set again to transform.

:control invert:

   The direction in which the normalization will occur for transform and transformpoint. The default 0 is taking in the range of the input used to fit and transforms it towards the normalised range. A value of 1 will expect an input of the normalized range to transform back to the original range.


:message fit:

   :arg dataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` to normalize

   Compute the normalization factors from a :fluid-obj:`DataSet` or a :fluid-obj:`DataSeries` and store them internally. If a DataSet and a DataSeries share the same name the object cannot be identified, and an error is reported: give them different names.

:message transform:

   :arg sourceDataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` to normalize

   :arg destDataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` to populate with normalized data

   Transform a :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` using learned extrema from ``fit`` and copy the results to the destination. The source and destination must be the same kind (a DataSet into a DataSet, or a DataSeries into a DataSeries), and a DataSeries keeps the ids and lengths of its series. The source and the destination may be the same object.

:message fitTransform:

   :arg sourceDataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` to normalize

   :arg destDataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` to populate with normalized data

   Normalize a :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` and copy the results to the destination, which must be the same kind.

:message inverseTransform:

   :arg sourceDataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` of data to transform from the normalized scale to the original scale.

   :arg destDataSet: The :fluid-obj:`DataSet` or :fluid-obj:`DataSeries` to write the transformed data to, of the same kind as the source.

   :arg action: A function to run when processing is complete

   Un-normalize a :fluid-obj:`DataSet` or :fluid-obj:`DataSeries`, using the learned statistics from a previous call to ``fit``.

:message transformPoint:

   :arg sourceBuffer: A |buffer| with the new data point

   :arg destBuffer: A |buffer| to contain the normalized value

   Normalize a single data point, using the learned extrema from a previous call to ``fit``

:message inverseTransformPoint:

  :arg sourceBuffer: A |buffer| with the data in the normalized range

  :arg destBuffer: A |buffer| to write the output of the transformation to

  :arg action: A function to run when processing is complete

  Un-normalize a data point, using the learned statistics from a previous call to ``fit``
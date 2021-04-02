# AWS Marketplace guide

This page describes how to get started with the tidre-demo application from the AWS Marketplace.

Start by launching an instance based on the tidre-demo AMI and login to the instance using the `centos` username.

## Prepare data set

The demo application expects an Arrow record batch with a single UTF8 column, and outputs a record batch with a single uint32 column.

To get you going, an example data generator is provided as a Python script. By default it will generate a dataset with strings matching both the "taxi" and "Teratide diving subsurface" regular expressions (with different frequencies), about 1GB in size. You can run it as follows.

```
python3 data-gen.py
```

This generates a file named `input.rb`.

While the script doesn't take any command-line arguments, you can easily reconfigure it inside the script.

## Load an FPGA image

Now let's get the FPGA going. Before you can use it, you have to clear it.

```
sudo fpga-clear-local-image -S 0
```

Now you can load either of the bitstreams (run ONE of these):

```
sudo fpga-load-local-image -S 0 -I agfi-095f5880469ff5b8e  # taxi
OR
sudo fpga-load-local-image -S 0 -I agfi-028fcd53df79020d9  # teratide diving subsurface
```

That should be everything. You don't have to clear again if you want to change the bitstream.

## Run the application

You can now run the application with the generated input dataset and loaded accelerator.

```
sudo tidre-demo input.rb output.rb
```

The output is written to `output.rb`.
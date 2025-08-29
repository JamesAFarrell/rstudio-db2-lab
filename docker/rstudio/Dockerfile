FROM rocker/rstudio:4.3.1

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libssl-dev \
    libcurl4-openssl-dev \
    libxml2-dev \
    unixodbc \
    unixodbc-dev \
    odbcinst \
    wget \
    unzip \
    sudo \
    && rm -rf /var/lib/apt/lists/*

# Copy IBM Data Server ODBC/CLI driver
COPY v11.5.8_linuxx64_odbc_cli.tar.gz /tmp/

# Extract and install driver
RUN mkdir -p /opt/ibm/db2 && \
    tar -xzf /tmp/v11.5.8_linuxx64_odbc_cli.tar.gz -C /opt/ibm/db2 --strip-components=1 && \
    rm /tmp/v11.5.8_linuxx64_odbc_cli.tar.gz

# Environment variables for DB2 CLI
ENV DB2CLI=/opt/ibm/db2/clidriver
ENV PATH=$DB2CLI/bin:$PATH
ENV LD_LIBRARY_PATH=$DB2CLI/lib:$LD_LIBRARY_PATH

# Register the driver with unixODBC
RUN echo "[IBM DB2 ODBC DRIVER]\n\
Description=IBM DB2 ODBC Driver\n\
Driver=/opt/ibm/db2/clidriver/lib/libdb2o.so\n\
FileUsage=1\n\
DontDLClose=1" > /etc/odbcinst.ini

# Configure DSN for DB2 CLI
RUN mkdir -p $DB2CLI/cfg && \
    echo "[PR_SAIL]\n\
Database=TESTDB\n\
Hostname=db2\n\
Port=50000\n\
Protocol=TCPIP\n\
Driver=/opt/ibm/db2/clidriver/lib/libdb2o.so" > $DB2CLI/cfg/db2cli.ini

# Configure system DSN for unixODBC
RUN printf "[PR_SAIL]\nDriver=IBM DB2 ODBC DRIVER\nDatabase=TESTDB\nHostname=db2\nPort=50000\nProtocol=TCPIP\n" > /etc/odbc.ini

The SPOC Verifier Streamlit App and API is deployed to an AWS EC2 Virtual Machine. On the VM, we run three Docker containers, `spoc_api_1`, `spoc_verifier_1`, and `spoc_http_1` with a mounted Docker volume `paper_tei` containing the TEI-XML of the papers.

To create the volume on the VM, first extract the papers tar file in the ubuntu user's directory and run the following command:

` docker volume create --driver local --opt type=none --opt device=/home/ubuntu/papers_tei --opt o=bind papers_tei` 
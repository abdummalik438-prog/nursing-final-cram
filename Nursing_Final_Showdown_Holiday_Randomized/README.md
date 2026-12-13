# Nursing Final Showdown — Holiday Edition
Python 3, no dependencies. Run `python3 server.py`, open http://localhost:8000. Host creates a room, players join using the room code. Host reveals and advances. Scoring is 100 points per fully correct question (no partial credit). Rooms are in memory and disappear on restart. To deploy separately on Render, upload these files to a NEW GitHub repository, create a new Web Service using Python, build command `echo Ready`, start command `python server.py`. Share the new service URL and room code. Test with two browsers first. No 60-player load test has been performed.

Question order is shuffled once per new room, with case-study blocks kept together in original order. Answer options and NGN groups remain fixed to preserve rationale labels.

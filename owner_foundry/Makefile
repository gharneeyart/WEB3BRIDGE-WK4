-include .env

deploy-lisk:
	forge script script/Owner.s.sol \
		--rpc-url $(LISK_SEPOLIA_URL) \
		--account privatekey \
		--sender $(YOUR_ADDRESS) \
		--broadcast \
		-vvvv

deploy-arc:
	forge script script/Owner.s.sol \
		--rpc-url $(ARC_TESTNET_URL) \
		--account privatekey \
		--sender $(YOUR_ADDRESS) \
		--broadcast \
		-vvvv
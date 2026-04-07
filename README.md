# Dynamic-NFT-Metadata-Updater
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/token/ERC721/ERC721.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract DynamicNFT is ERC721, Ownable {
    mapping(uint256 => string) public tokenURIs;

    constructor() ERC721("DynamicBaseNFT", "DBN") Ownable(msg.sender) {}

    function mint(address to, uint256 tokenId, string memory initialURI) external onlyOwner {
        _safeMint(to, tokenId);
        tokenURIs[tokenId] = initialURI;
    }

    function updateTokenURI(uint256 tokenId, string memory newURI) external onlyOwner {
        require(ownerOf(tokenId) != address(0), "Token not minted");
        tokenURIs[tokenId] = newURI;
    }

    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        return tokenURIs[tokenId];
    }
}
